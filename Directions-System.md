## Introduction
This guide will walk you through our Mauá Map's navigation system, designed to help users find their way around efficiently and accurately.

Our system uses a graph-based model, where:
- **Nodes** represent points in our navigation network
- **Edges** represent paths between these points

We use the **A*** **algorithm** for finding the best routes, and store all our data in a **PostgreSQL/PostGIS database**. Read more about it at [PostGIS Documentation](https://postgis.net/documentation/)

> [!NOTE]
> This system is built for São Paulo, Brazil 🇧🇷, using specific geographic coordinates that ensure accuracy for our location.

## Understanding Our Coordinate Systems
We use two main coordinate systems:

1. **WGS 84 (SRID: 4326)**: Our global positioning system.
2. **UTM Zone 23S (SRID: 32723)**: Used for accurate distance calculations.

We convert from WGS 84 to UTM Zone 23S when calculating distances. This ensures we're measuring in meters, not degrees, giving us much more accurate results for our local area.

For more details on coordinate systems and their importance in our calculations, see the [Calculating Edge Costs](#calculating-edge-costs) section.

## Our Database Structure
As far as the navigation network of this project, our system uses two main tables: **Nodes** and **Edges**.

### Nodes Table
The Nodes table represents points in our navigation network.

```mermaid
erDiagram
    NODES {
        UUID id PK
        geometry(Point) coordinates
        timestamp updated_at
        timestamp created_at
    }
```

#### Key features:
- **id**: A unique identifier for each node (UUID).
- **coordinates**: A geometry(Point) type column that uses the PostGIS extension.
- **updated_at**: Timestamp of the last update.
- **created_at**: Timestamp of when the node was created.

We use the **PostGIS** extension to handle geographic data in our **PostgreSQL database**. PostGIS adds support for geographic objects, allowing us to store and query location data efficiently.

Example SQL to create this table:
```sql
CREATE TABLE public.nodes (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  coordinates geometry(Point) NOT NULL,
  updated_at timestamp(3) with time zone NOT NULL DEFAULT now(),
  created_at timestamp(3) with time zone NOT NULL DEFAULT now()
);

CREATE INDEX idx_nodes_geom ON nodes USING GIST (coordinates);
```

> [!NOTE]
> The **GiST index** on the coordinates column helps to speed up spatial queries. Read more at [PostGIS Spatial Indexing](https://postgis.net/workshops/postgis-intro/indexing.html)

### Edges Table
The Edges table defines connections between nodes, storing information about the paths.

```mermaid
erDiagram
    EDGES {
        UUID id PK
        UUID start_node_id FK
        UUID end_node_id FK
        numeric cost
        enum_edges_type type
        timestamp updated_at
        timestamp created_at
    }
```

#### Key features:
- **id**: A unique identifier for each edge (UUID).
- **start_node_id**: References the starting node (foreign key to Nodes table).
- **end_node_id**: References the ending node (foreign key to Nodes table).
- **cost**: The distance in meters between the start and end nodes (can be NULL).
- **type**: An enum classifying the type of path (default is 'path').
- **updated_at**: Timestamp of the last update.
- **created_at**: Timestamp of when the edge was created.

Example SQL to create this table:
```sql
CREATE TABLE public.edges (
  id uuid NOT NULL DEFAULT gen_random_uuid(),
  start_node_id uuid NOT NULL,
  end_node_id uuid NOT NULL,
  cost numeric NULL,
  updated_at timestamp(3) with time zone NOT NULL DEFAULT now(),
  created_at timestamp(3) with time zone NOT NULL DEFAULT now(),
  type enum_edges_type NULL DEFAULT 'path'::enum_edges_type
);

CREATE INDEX idx_edges_nodes ON edges (start_node_id, end_node_id);
```

The `enum_edges_type` is defined in the **Edges Collection** [collections/edges.ts](https://github.com/ruymon/maua-map/blob/main/src/collections/edges.ts) and describes the types of edges:

* `crosswalk`: A perpendicular path to to a line segment created by a road.
* `path`: A generic walkway
* `staircase`: A stair

For reference, the distintion of a edge type may be used in the future to provide accessible routes for users who can't use stairs.

## How We Place Nodes
We carefully place nodes to balance accuracy with system performance:

1. We add nodes to accurately represent paths, especially curved ones.
2. We place nodes at key points like corners, intersections, or changes in path type, even if there's no Point of Interest (POI) there.
3. We assign a reference node to each POI (like classrooms or restrooms), typically near its entrance.

For maintenance, users should manage nodes from the Admin Panel. It's crucial to keep an up-to-date backup CSV as described in the [Map Layers documentation](https://github.com/ruymon/maua-map/wiki/Map-Layers).

> [!CAUTION]
> Editing nodes or edges in production can significantly impact route calculations for all users. Always test changes thoroughly before applying them to the live system.

## Calculating Edge Costs
In our system, edges can be thought of as vectors between two points. The cost of an edge is its length in meters, which is analogous to the norm (magnitude) of the vector.

We calculate this using the `ST_Distance` function from PostGIS. Read more at [PostGIS ST_Distance reference](https://postgis.net/docs/ST_Distance.html)

Example SQL:
```sql
INSERT INTO edges (start_node_id, end_node_id, cost)
SELECT 
    n1.id AS start_node_id,
    n2.id AS end_node_id,
    ST_Distance(
        ST_Transform(n1.coordinates, 32723),
        ST_Transform(n2.coordinates, 32723)
    ) AS cost
FROM 
    nodes n1
JOIN 
    nodes n2 ON n1.id < n2.id
WHERE 
    ST_DWithin(
        ST_Transform(n1.coordinates, 32723),
        ST_Transform(n2.coordinates, 32723),
        5
    );
```

This query creates edges between nodes that are within **5 meters** of each other. We transform the coordinates to UTM Zone 23S (SRID: 32723) to ensure accurate distance calculation in meters. Read more about coordinate system transformation at [Understanding Our Coordinate Systems](#understanding-our-coordinate-systems)

It's important to note that we use the **UTM projection** for these calculations. If we used raw `latitude/longitude` values *(WGS 84)*, we would get inaccurate results because these are angular measurements, not linear distances. The UTM projection allows us to work with meters directly, which is much more suitable for our local-scale calculations.

## Finding the Best Path with A* 

We use the **A*** **algorithm** *(A star)* to find the best route between two points. It works by considering:

1. The cost to reach a node
2. An estimate of the remaining cost to the destination
3. The sum of these two values

Here's a simple visualization:
```mermaid
graph LR
    A[Start] -->|Cost: 0| B[Midpoint]
    B -->|"Cost: 5 (Estimate to end: 3)"| C[End]
```

A* balances speed and accuracy, making it ideal for our campus navigation needs.

## Managing Our System
We have an admin panel at `/admin` where you can:

- Add, edit, or remove nodes
- Connect nodes with edges
- Adjust costs if needed

During development, you can see nodes and edges on the main map to check their placement.

By following these guidelines, we can maintain an efficient and accurate navigation system for our campus. Remember, the goal is to provide the best possible directions for our users!
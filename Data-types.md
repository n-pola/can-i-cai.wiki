# Components

```typescript
/** Component in the mongodb */
export interface Component {
  id: string; // assigned by db
  name: string;
  manufacturer: ObjectId;
  category: ObjectId;
  type: 'input' | 'output' | 'input-output';
  compatible: boolean;
  minimalRequiredVersion?: string;
  additionalInfo?: string;
}

/** Component after being populated with manufacturer and category from mongoose */
export interface PopulatedComponent extends Omit<Component, 'manufacturer' | 'category'> {
  manufacturer: Manufacturer;
  category: Category;
}

/** Custom component in the mongodb */
export interface CustomComponent extends Omit<Component, 'id' | 'manufacturer'> {
  manufacturer: string;
}

/** Custom component after being populated with category from mongoose */
export interface PopulatedCustomComponent extends Omit<CustomComponent, 'category'> {
  category: Category;
}
```

# Category
```typescript
/** Category in mongodb */
export interface Category {
  name: {
    de: string;
    en: string;
  };
  icon: string;
}
```

# Manufacturer
```typescript
/** Manufacturer in mongodb */
export interface Manufacturer {
  name: string;
}
```

# Workflows
```typescript
/** Neighboring edges of a node */
interface Adjacency {
  /** Incoming edges (ids) */
  in: string[];
  /** Outgoing edges (ids) */
  out: string[];
}

/** Edge connecting two nodes */
export interface Edge {
  /** Node(id) the edge is starting from */
  source: string;
  /** Node(id) the edge points to */
  target: string;
}

/** Workflow representation in the frontend */
export interface Workflow {
  name?: string;
  adjacencies: Map<string, Adjacency>;
  nodes: Map<string, PopulatedComponent | PopulatedCustomComponent>;
  edges: Map<string, Edge>;
}

/**
 * Workflow saved in the database or local storage
 * 2d array due to parsing of maps to arrays in JSON
 */
export interface SavedWorkflow {
  name: string;
  adjacencies: [id: string, data: Adjacency][];
  nodes: [id: string, data: ObjectId | PopulatedCustomComponent][];
  edges: [id: string, data: Edge][];
}
```

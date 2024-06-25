# Components

```typescript
export type ComponentType = 'custom' | 'external-image';

export interface ComponentBase {
  id: string;
  name: string;
  type: ComponentFunctionType[];
  compatible: boolean;
  minimalRequiredVersion?: string;
  additionalInfo?: string;
  dataType?: ComponentType;
}

/** Component in the mongodb */
export interface Component extends ComponentBase {
  id: string; // assigned by db
  manufacturer: ObjectId;
  category: ObjectId;
}

/** Component after being populated with manufacturer and category from mongoose */
export interface PopulatedComponent extends Omit<Component, 'manufacturer' | 'category'> {
  manufacturer: Manufacturer;
  category: Category;
}

/** Custom component in saved workflows (responses and json) */
export interface CustomComponent extends ComponentBase {
  manufacturer: string;
  category: string;
}

/** Custom component in saved workflow in db */
export interface DatabaseCustomComponent extends Omit<CustomComponent, 'category'> {
  category: ObjectId;
}

/** Custom component after being populated with category from mongoose */
export interface PopulatedCustomComponent extends Omit<CustomComponent, 'category'> {
  category: Category;
}

```

# Category
```typescript
/** Category in mongodb and as file */
export interface Category {
  id: string; // assigned by db
  name: {
    de: string;
    en: string;
  };
  icon: string;
  types: ComponentFunctionType[];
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
import { CustomComponent, PopulatedComponent, PopulatedCustomComponent } from './components';

/** Neighboring edges of a node */
export interface Adjacency {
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

/** data of a single node */
export type Node = PopulatedComponent | PopulatedCustomComponent;

/** Workflow representation in the frontend */
export interface Workflow {
  name?: string;
  adjacencies: Map<string, Adjacency>;
  nodes: Map<string, Node>;
  edges: Map<string, Edge>;
}

/** Node data to reconstruct node in frontend, saved in db */
interface SavedNodeData {
  componentId: string;
  satisfiesMinimalVersion?: boolean;
}

/**
 * Workflow saved in the database or local storage
 */
export interface SavedWorkflow {
  name: string;
  id: string; // assigned by db or frontend
  adjacencies: { id: string; data: Adjacency }[];
  nodes: { id: string; data: SavedNodeData }[];
  customNodes: { id: string; data: CustomComponent }[];
  edges: { id: string; data: Edge }[];
}
```

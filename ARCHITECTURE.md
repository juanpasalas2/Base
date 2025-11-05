# Guía de Screaming Architecture - Stockly

## 🎯 ¿Qué es Screaming Architecture?

**Screaming Architecture** es un concepto de Robert C. Martin donde la estructura del proyecto debe "gritar" su **propósito de negocio**, no las herramientas técnicas que utiliza.

### Principios Clave

- **Organización por dominio**: Agrupar código por funcionalidad de negocio (Inventory, Orders, Suppliers)
- **Framework agnóstico**: React/Vite/Tailwind son detalles de implementación
- **Propósito evidente**: Al ver `features/inventory/` sabes que es sobre gestión de inventario
- **Alta cohesión**: Todo lo relacionado con Inventory está junto
- **Bajo acoplamiento**: Cada feature es independiente

---

## 📂 Comparación de Estructuras

### ❌ Antes: Organizada por Capas Técnicas

```
src/
├── components/       # Todos los componentes mezclados
├── hooks/           # Todos los hooks juntos
├── services/        # Todos los services juntos
├── types/           # Todos los tipos juntos
└── pages/           # Todas las páginas juntas
```

**Problemas:**
- Archivos relacionados dispersos en 5+ carpetas diferentes
- Para trabajar en Inventory debes navegar por toda la estructura
- No es evidente qué hace la aplicación
- Difícil escalar cuando crece el proyecto

### ✅ Después: Organizada por Dominio

```
src/features/
├── inventory/       # Todo sobre inventario
├── orders/          # Todo sobre pedidos
├── suppliers/       # Todo sobre proveedores
└── analytics/       # Todo sobre reportes
```

**Beneficios:**
- Todo Inventory en un solo lugar
- Propósito evidente del sistema
- Fácil de encontrar, modificar y testear
- Escalable sin tocar otros módulos

---

## 🏗️ Estructura Completa del Proyecto

```
src/
├── features/                    # 🎯 DOMINIO DE NEGOCIO
│   ├── inventory/              # Gestión de inventario
│   │   ├── components/
│   │   │   ├── ProductCard/
│   │   │   │   ├── ProductCard.tsx
│   │   │   │   └── ProductCard.css
│   │   │   ├── ProductTable/
│   │   │   │   ├── ProductTable.tsx
│   │   │   │   └── ProductTable.css
│   │   │   ├── StockAlert/
│   │   │   │   ├── StockAlert.tsx
│   │   │   │   └── StockAlert.css
│   │   │   └── AddProductModal/
│   │   │       ├── AddProductModal.tsx
│   │   │       └── AddProductModal.css
│   │   ├── pages/
│   │   │   └── InventoryPage/
│   │   │       ├── InventoryPage.tsx
│   │   │       └── InventoryPage.css
│   │   ├── hooks/
│   │   │   ├── useProducts.ts
│   │   │   ├── useStockAlerts.ts
│   │   │   └── useProductFilters.ts
│   │   ├── services/
│   │   │   └── inventory.service.ts
│   │   ├── types/
│   │   │   └── inventory.types.ts
│   │   └── store/
│   │       └── inventory.store.ts      # Zustand store
│   │
│   ├── orders/                 # Gestión de pedidos
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── store/
│   │
│   ├── suppliers/              # Gestión de proveedores
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   ├── types/
│   │   └── store/
│   │
│   ├── analytics/              # Dashboard y reportes
│   │   ├── components/
│   │   ├── pages/
│   │   ├── hooks/
│   │   ├── services/
│   │   └── types/
│   │
│   └── auth/                   # Autenticación
│       ├── components/
│       ├── pages/
│       ├── hooks/
│       ├── services/
│       ├── types/
│       └── store/
│
├── shared/                     # 🔧 CÓDIGO COMPARTIDO
│   ├── components/             # Componentes UI reutilizables
│   │   ├── Button/
│   │   ├── Input/
│   │   ├── Modal/
│   │   ├── Table/
│   │   ├── Card/
│   │   └── Layout/
│   ├── hooks/
│   ├── utils/
│   ├── types/
│   └── constants/
│
├── lib/                        # 📚 CONFIGURACIÓN DE LIBRERÍAS
│   ├── react-query.ts
│   ├── axios.ts
│   └── zod.ts
│
├── routes/                     # 🛣️ RUTAS
│   ├── index.tsx
│   └── ProtectedRoute.tsx
│
├── App.tsx
├── main.tsx
└── index.css
```

---

## 🎨 Organización de Estilos

### Principio: CSS Co-localizado + Tailwind

Stockly usa **Tailwind CSS** como sistema principal. Los archivos `.css` se usan solo para casos específicos.

### ✅ Cuándo Usar Tailwind (Inline)

```tsx
// ✅ Preferir Tailwind para estilos comunes
export const ProductCard = ({ product }: ProductCardProps) => {
  return (
    <div className="flex flex-col gap-4 p-6 rounded-lg bg-white shadow-md">
      <h3 className="text-xl font-semibold">{product.name}</h3>
      <p className="text-sm text-gray-600">{product.description}</p>
    </div>
  );
};
```

### ✅ Cuándo Crear Archivo `.css`

Crear archivo CSS solo para:

1. **Animaciones complejas**
2. **Overrides de librerías externas** (TanStack Table, Recharts)
3. **Estilos que no se pueden hacer con Tailwind**

### Convenciones de Nombres

**Usar kebab-case para clases CSS:**

```css
/* ✅ Correcto */
.product-card { }
.stock-alert { }
.modal-overlay { }

/* ❌ Incorrecto */
.productCard { }        /* camelCase */
.StockAlert { }         /* PascalCase */
```

---

## 🔧 Stack Tecnológico

### React Query (TanStack Query)

**Ubicación**: `features/[feature]/hooks/`

```typescript
// features/inventory/hooks/useProducts.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { InventoryService } from '../services/inventory.service';

export function useProducts() {
  return useQuery({
    queryKey: ['products'],
    queryFn: InventoryService.getProducts,
  });
}

export function useCreateProduct() {
  const queryClient = useQueryClient();
  
  return useMutation({
    mutationFn: InventoryService.createProduct,
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['products'] });
    },
  });
}
```

### Zustand

**Ubicación**: `features/[feature]/store/`

```typescript
// features/inventory/store/inventory.store.ts
import { create } from 'zustand';

interface InventoryStore {
  selectedProducts: string[];
  filters: ProductFilters;
  setFilters: (filters: Partial<ProductFilters>) => void;
}

export const useInventoryStore = create<InventoryStore>((set) => ({
  selectedProducts: [],
  filters: {},
  setFilters: (filters) => set((state) => ({ 
    filters: { ...state.filters, ...filters } 
  })),
}));
```

### React Hook Form + Zod

**Ubicación**: `features/[feature]/types/` + `components/`

```typescript
// features/inventory/types/inventory.types.ts
import { z } from 'zod';

export const productSchema = z.object({
  name: z.string().min(3),
  price: z.number().positive(),
  stock: z.number().int().nonnegative(),
});

export type ProductFormData = z.infer<typeof productSchema>;
```

```tsx
// features/inventory/components/AddProductModal.tsx
import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { productSchema } from '../../types/inventory.types';

export const AddProductModal = () => {
  const { register, handleSubmit, formState: { errors } } = useForm({
    resolver: zodResolver(productSchema),
  });

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register('name')} />
      {errors.name && <span>{errors.name.message}</span>}
    </form>
  );
};
```

### TanStack Table

**Ubicación**: `features/[feature]/components/`

```tsx
// features/inventory/components/ProductTable.tsx
import { useReactTable, getCoreRowModel, flexRender } from '@tanstack/react-table';

export const ProductTable = () => {
  const table = useReactTable({
    data: products,
    columns,
    getCoreRowModel: getCoreRowModel(),
  });

  return (
    <table>
      <thead>
        {table.getHeaderGroups().map(headerGroup => (
          <tr key={headerGroup.id}>
            {headerGroup.headers.map(header => (
              <th key={header.id}>
                {flexRender(header.column.columnDef.header, header.getContext())}
              </th>
            ))}
          </tr>
        ))}
      </thead>
    </table>
  );
};
```

### Recharts

**Ubicación**: `features/analytics/components/`

```tsx
// features/analytics/components/SalesChart.tsx
import { LineChart, Line, XAxis, YAxis, Tooltip } from 'recharts';

export const SalesChart = ({ data }) => {
  return (
    <LineChart width={600} height={300} data={data}>
      <XAxis dataKey="month" />
      <YAxis />
      <Tooltip />
      <Line type="monotone" dataKey="sales" stroke="#3b82f6" />
    </LineChart>
  );
};
```

### Date-fns

**Ubicación**: `shared/utils/formatters.ts`

```typescript
// shared/utils/formatters.ts
import { format, formatDistance, parseISO } from 'date-fns';
import { es } from 'date-fns/locale';

export const formatters = {
  date: (date: string | Date) => {
    const dateObj = typeof date === 'string' ? parseISO(date) : date;
    return format(dateObj, 'dd/MM/yyyy', { locale: es });
  },
  
  relative: (date: string | Date) => {
    const dateObj = typeof date === 'string' ? parseISO(date) : date;
    return formatDistance(dateObj, new Date(), { addSuffix: true, locale: es });
  },
  
  currency: (amount: number) => {
    return new Intl.NumberFormat('es-ES', {
      style: 'currency',
      currency: 'EUR',
    }).format(amount);
  },
};
```

---

## 📝 Guía de Uso

### 1. Crear un Nuevo Feature

```bash
mkdir -p src/features/nueva-feature/{components,pages,hooks,services,types,store}
```

### 2. Crear un Nuevo Componente

```bash
mkdir -p src/features/inventory/components/NuevoComponente
touch src/features/inventory/components/NuevoComponente/NuevoComponente.tsx
touch src/features/inventory/components/NuevoComponente/NuevoComponente.css
```

**Estructura del componente:**

```tsx
// NuevoComponente.tsx
import { memo } from 'react';
import './NuevoComponente.css';

interface NuevoComponenteProps {
  title: string;
}

const NuevoComponenteComponent = ({ title }: NuevoComponenteProps) => {
  return (
    <div className="flex flex-col gap-4 p-4">
      <h3 className="text-xl font-semibold">{title}</h3>
    </div>
  );
};

export const NuevoComponente = memo(NuevoComponenteComponent);
```

### 3. Importar desde Otros Módulos

```typescript
// Importar componentes
import { ProductCard } from '@/features/inventory/components/ProductCard';

// Importar services
import { InventoryService } from '@/features/inventory/services/inventory.service';

// Importar types
import type { Product } from '@/features/inventory/types/inventory.types';

// Importar hooks
import { useProducts } from '@/features/inventory/hooks/useProducts';

// Importar store
import { useInventoryStore } from '@/features/inventory/store/inventory.store';
```

### 4. Organizar Tests

```
features/inventory/
├── components/
│   ├── ProductCard.tsx
│   └── __tests__/
│       └── ProductCard.test.tsx
├── hooks/
│   ├── useProducts.ts
│   └── __tests__/
│       └── useProducts.test.ts
```

---

## 🎯 Reglas de Oro

### ✅ Hacer

1. **Un feature = Una carpeta**: Todo relacionado con Inventory va en `features/inventory/`
2. **Componente = Carpeta con TSX + CSS**: Cada componente en su propia carpeta
3. **CSS co-localizado**: El CSS siempre junto al componente
4. **Clases en kebab-case**: `.product-card`, `.modal-overlay`
5. **Preferir Tailwind**: Usar `.css` solo para casos especiales
6. **Imports absolutos entre features**: `@/features/profile/components/ProfileCard`
7. **Tests junto al código**: `__tests__/` en cada carpeta
8. **Nombres descriptivos**: Archivos y carpetas con nombres claros

### ❌ Evitar

1. **CSS Modules**: No usar `.module.css`, usar `.css` normal
2. **camelCase en CSS**: No usar `.modalAlert`, usar `.modal-alert`
3. **Lógica compartida en features**: Si dos features necesitan lo mismo, crear en `src/shared/`
4. **Mezclar dominios**: No poner código de Orders en Inventory
5. **Componentes globales en features**: Botones, inputs genéricos van en `src/shared/components/`
6. **Imports circulares**: Un feature no debe importar de otro que lo importa

---

## 🚀 Aplicar a Otros Módulos

Esta estructura se aplica a todos los features:

```
src/features/
├── inventory/        # Gestión de inventario
├── orders/          # Sistema de pedidos
├── suppliers/       # Gestión de proveedores
├── analytics/       # Dashboard y reportes
└── auth/            # Autenticación
```

Cada feature es **independiente** y **autocontenido**.

---

## 📊 Ejemplo Práctico: Agregar Campo de Categoría

### Paso a Paso

**1. Actualizar tipos** (`types/inventory.types.ts`):
```typescript
export interface Product {
  id: string;
  name: string;
  category: string;  // ← Nuevo campo
}
```

**2. Actualizar service** (`services/inventory.service.ts`):
```typescript
static async updateProduct(id: string, data: Partial<Product>) {
  // La lógica ya maneja campos dinámicos
  return await api.put(`/products/${id}`, data);
}
```

**3. Actualizar UI** (`components/ProductTable.tsx`):
```typescript
{
  accessorKey: 'category',
  header: 'Categoría',
}
```

✅ **Resultado**: Todo el cambio se hizo en `features/inventory/` sin tocar otros módulos

---

**Autor:** Equipo Stockly  
**Última actualización:** Noviembre 2025

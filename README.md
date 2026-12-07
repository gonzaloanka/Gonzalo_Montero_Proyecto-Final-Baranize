# Digitalización de albaranes

Frontend en Next.js para gestionar los albaranes de una empresa: clientes, proyectos y albaranes desde un panel web. Es el proyecto final de una asignatura de la U-tad y trabaja contra la API de Bildy.

## Qué tiene

- Registro, verificación del email con código y login. El token JWT se guarda en el navegador para el resto de peticiones.
- Panel con menú lateral para moverse entre secciones.
- Clientes: listado, alta, subida de logo y borrado.
- Proyectos: listado, alta, edición y borrado, cada uno asociado a un cliente.
- Albaranes: creación (de horas o de material), listado, borrado y descarga en PDF.

## Tecnologías

- Next.js 15 (App Router)
- React 19
- CSS propio por página, sin librerías de componentes

## Cómo arrancarlo

```bash
npm install
npm run dev
```

Se abre en `http://localhost:3000`. No hace falta configurar nada más porque consume la API ya desplegada.

## Estructura

```
src/
├── app/
│   ├── login/ register/ verify/   # acceso y alta de usuario
│   └── dashboard/
│       ├── clients/
│       ├── projects/
│       └── albaranes/             # listado y create/
└── ui/                            # header, footer y sidebar
```

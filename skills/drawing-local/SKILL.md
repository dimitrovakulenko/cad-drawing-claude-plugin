---
name: drawing-local
description: Work on a DWG or DXF file stored on this machine through CAD Drawing Local — finding which folders are readable, opening a drawing, querying entities, blocks, attributes and layers, rendering views to PNG or SVG, editing geometry and properties, and saving the result with cad.save_as. Use whenever the task names a .dwg or .dxf file on disk, or asks to inspect, measure, render or change a CAD drawing without AutoCAD.
---

# Work on a local DWG

This server opens drawings from a fixed set of allowed folders and keeps every edit **in
memory**. Nothing is written until `cad.save_as`, and the file that was opened is never
modified in place.

## Always start with the roots

`cad.list_roots` reports the folders this process may read. Call it before searching for
a file or guessing a path — a path outside those roots is refused, and the fix is to add
the folder to the Claude Code session, not to retry.

Then `cad.open_file` with a `rootUri` it returned plus a path relative to that root. The
`documentId` that comes back identifies the drawing in every later call.

## Read before you render

`cad.query_objects` filters and counts; `cad.get_objects` returns the detail for the ids
it found. Both take a `properties` argument: `"summary"` by default, `"full"`, or an
array of property names when only a few matter. Ask for the narrow form — a full dump of
a large drawing wastes the window and buries the answer.

`cad.list_types` and `cad.describe_type` explain what a type carries, which is quicker
than fetching a sample and inferring it.

For "which blocks are on these layers" style questions, query the block references and
read their attributes; do not render an image to look for them.

## Render to show, not to inspect

`cad.render_view` produces one image; `cad.show_renders` covers several in one call.
Use them to let the user *see* something — a layout, a block, a region after an edit.
Do not use a render to find out what is in the drawing; query it instead.

## Editing

`cad.add_entities`, `cad.update_entities`, `cad.delete_entities`, `cad.move_entities`,
`cad.copy_entities`, `cad.set_entity_properties` and `cad.set_object_properties` cover
geometry, text, dimensions, leaders, fills and properties. `cad.create_symbol` adds
layers, styles and linetypes; `cad.create_document` starts a drawing with no template.

Two things to say out loud when editing:

- **Dimensions are non-associative.** They do not follow the geometry they measured, so
  moving or resizing something leaves its dimension reading the old value.
- **Style edits do not regenerate cached graphics**, so a restyled entity may render as
  it was until it is rebuilt.

## Saving

`cad.save_as` writes a new DWG into an allowed folder. Until it is called, the work
exists only in this process and is lost when the server stops. Say so before a long
editing session, and confirm the target path with the user rather than overwriting
their original.

## What is not here

Upload, stored-file listing, retention, sharing and import-by-URL belong to the hosted
connector. On this local connection, `cad.save_as` is the way a drawing is written, and
`cad.list_documents` lists only what this process has opened.

Chat attachments are not passed to a local server. If the user attaches a drawing, ask
them to save it into an allowed folder, then open it from there.

## Allowance

The first 100 billable calls work offline and anonymously. After that the server needs a
signed-in account and an internet connection, and refuses billable calls without one —
there is no anonymous fallback once signed in. `cad.license_status` reports the current
position; discovery, status and close calls never count. If calls start being refused,
check `cad.license_status` before assuming the drawing or the path is at fault.

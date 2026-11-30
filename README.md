# WEST demo projects

Demo sites for WEST (Wright Energy Storage Technologies). Each project lives in its own folder and deploys as its own Vercel project, with that folder set as the **Root Directory**.

| Project | Folder | What it is |
| --- | --- | --- |
| Storage skid | [`storage-skid/`](storage-skid/) | Single-page site for the containerised storage skid, with an interactive 3D model, Envoy module specs and a string builder |

`tools/stl_to_web.py` converts a CAD export (binary STL) into the web model a site loads. It sits outside the project folders so Vercel deploys each site as plain static files.

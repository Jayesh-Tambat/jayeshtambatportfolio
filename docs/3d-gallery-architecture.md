# 3D Art Gallery Portfolio — Architecture

## Experience
A first-person, realistic 3D art-gallery walkthrough. Visitors enter a long contemporary gallery and use the mouse wheel (or touch/keyboard controls) to move forward through the space. Project frames are mounted on alternating left and right walls. Hovering a frame highlights it; selecting it opens a project case study. Returning from a case study restores the visitor's previous gallery position.

## Technical direction
- Existing app: React 18 + Create React App. Preserve this baseline initially; do not migrate build tooling as part of the first 3D implementation.
- 3D rendering: Three.js through React Three Fiber.
- 3D helpers: Drei.
- Animation: GSAP for camera motion and UI transitions.
- Routing: existing React Router 6.
- Styling: CSS modules / component CSS consistent with the current repository until a broader styling migration is justified.

## Runtime architecture
- `GalleryExperience`: page-level composition and loading/error boundary.
- `GalleryCanvas`: R3F Canvas, renderer configuration, camera and scene.
- `GalleryEnvironment`: corridor shell, floor, ceiling, wall materials and lighting.
- `GalleryCameraRig`: first-person camera position and scroll/touch/keyboard movement.
- `ArtworkFrame`: reusable wall-mounted frame, artwork texture, title plaque and hover/click interaction.
- `ArtworkRegistry`: data-driven project definitions (title, category, year, image, route, wall side and depth).
- `GalleryHUD`: minimal instructions, progress and accessible navigation.
- `ProjectDetail`: route-based case-study experience.

## Interaction rules
1. Scroll input advances the camera along the gallery's Z axis with eased motion and a bounded range.
2. The camera remains at a fixed eye height; no free-fly movement.
3. Frames are placed at measured intervals on alternating walls and face inward toward the visitor.
4. Hover highlights a frame and updates a project label in the HUD.
5. Click/tap navigates to the artwork's case-study route.
6. Returning to the gallery restores the prior camera depth.
7. Respect reduced-motion preferences and provide keyboard/touch alternatives.
8. On narrow/touch devices, provide explicit on-screen navigation controls and a simplified rendering mode.

## Performance and accessibility
- Cap device pixel ratio and use restrained shadow settings.
- Reuse geometries and materials; lazy-load artwork textures.
- Avoid expensive real-time reflections and excessive post-processing.
- Provide loading feedback, fallback UI, semantic project links, keyboard operation and reduced-motion behavior.
- Keep the project data separate from the 3D scene so real case studies can be added without editing scene logic.

## Delivery phases
1. Foundation: dependencies, scene shell, corridor geometry, first-person camera and scroll movement.
2. Exhibition: reusable artwork frames, project data and hover/click interactions.
3. Case studies: route transitions, detail templates and return-to-gallery position.
4. Polish: lighting, materials, responsive controls, optimization and deployment checks.

## Repository safety
Development takes place on `feat/3d-gallery-foundation`. Keep `main` unchanged until the feature is reviewed and tested.

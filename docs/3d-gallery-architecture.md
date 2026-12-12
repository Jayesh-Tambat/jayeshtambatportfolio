# 3D Art Gallery Portfolio — Architecture

## Experience
A first-person, realistic 3D art-gallery walkthrough. Visitors enter a long, bright, minimalist white gallery and use the mouse wheel (or touch/keyboard controls) to move forward and backward through the space. Project frames are mounted on alternating left and right walls in a zig-zag arrangement. As a visitor approaches a project, its frame detaches from its wall position and moves directly in front of the camera as the focused project presentation. Project information appears as a clean overlay beside or below the focused frame. Moving away returns the frame smoothly to its exact fixed wall position. Selecting the focused project opens its case study. Returning from a case study restores the visitor's previous gallery position.

## Visual direction
- Overall aesthetic: bright, white, minimal contemporary art gallery; calm, spacious and premium.
- White walls and ceiling, light-grey polished floor, restrained dark skirting and clean linear ceiling lights.
- Project artwork provides the primary color and visual contrast; avoid unnecessary decoration.
- Preserve generous negative space so the work remains the visual focus.
- The supplied gallery photograph is the mood and spatial reference: a clean, long exhibition corridor with framed artworks on both walls.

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
- `ArtworkFrame`: reusable wall-mounted frame, artwork texture, title plaque and focus/click interaction.
- `ArtworkRegistry`: data-driven project definitions (title, category, year, image, route, wall side and depth).
- `GalleryHUD`: minimal instructions, bottom progress timeline and accessible navigation.
- `ProjectDetail`: route-based case-study experience.

## Interaction rules
1. Scroll input advances or reverses the camera along the gallery's Z axis with eased motion and a bounded range.
2. The camera remains at a fixed human eye height; no free-fly movement.
3. Frames are placed at measured intervals on alternating walls and face inward toward the visitor.
4. Each frame has a fixed home transform on its wall and a focused transform in front of the camera.
5. As the visitor enters a project's focus range, animate that frame from its wall position to the front-of-camera presentation. Keep the movement controlled so it does not clip through or obstruct the camera.
6. Show project title, category and a short description in a minimal overlay beside or below the focused frame.
7. When the visitor moves outside the focus range, animate the frame back to its exact original wall transform. The transition must work in both forward and reverse directions.
8. The bottom horizontal timeline represents the full physical depth of the gallery. Its endpoints correspond to the entrance and end of the corridor; each project is represented by a dot positioned according to its actual depth.
9. Synchronize the timeline's progress indicator and active project dot with the camera's actual Z position, not merely the number of projects viewed. Timeline dots may be clickable shortcuts to project positions.
10. Click/tap on the focused frame or its project overlay to navigate to the case-study route.
11. Returning from a case study restores the prior camera depth and gallery state.
12. Respect reduced-motion preferences and provide keyboard/touch alternatives.
13. On narrow/touch devices, provide explicit on-screen navigation controls and a simplified rendering mode.

## Focus and navigation behavior
- Use one shared camera-depth state as the source of truth for camera movement, project focus detection and timeline progress.
- Define a focus interval for each project based on its gallery depth. Avoid multiple frames competing for focus at the same time.
- Interpolate between the wall-mounted and front-of-camera transforms; do not teleport frames.
- Preserve deterministic home transforms so every frame returns to its exact original placement.
- Handle rapid direction changes, scroll momentum and route transitions without animation conflicts.
- The timeline is a navigation aid and progress indicator; it must not imply that the visitor has physically reached a project unless the camera position confirms it.

## Performance and accessibility
- Cap device pixel ratio and use restrained shadow settings.
- Reuse geometries and materials; lazy-load artwork textures.
- Avoid expensive real-time reflections and excessive post-processing.
- Provide loading feedback, fallback UI, semantic project links, keyboard operation and reduced-motion behavior.
- Keep the project data separate from the 3D scene so real case studies can be added without editing scene logic.

## Delivery phases
1. Foundation: dependencies, scene shell, corridor geometry, first-person camera and scroll movement.
2. Exhibition: reusable artwork frames, zig-zag project placement, focus-to-front animation, project overlays and bottom timeline.
3. Case studies: route transitions, detail templates and return-to-gallery position.
4. Polish: lighting, materials, responsive controls, optimization and deployment checks.

## Repository safety
Development takes place on `feat/3d-gallery-foundation`. Keep `main` unchanged until the feature is reviewed and tested.

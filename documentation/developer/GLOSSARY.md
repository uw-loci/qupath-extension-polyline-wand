# Polyline Wand developer glossary

One name per concept in new code, comments and docs. The project-wide rules are in
`agents/extension-team/shared/NAMING_AND_CONCEPTS.md` (QPSC monorepo); this file adds the terms
specific to this extension and lists the names that must not change. Everything below was read
from the code; when the code changes, change this file in the same commit.

## Terms

| Concept | Use | Where |
|---|---|---|
| Engine | the algorithm that moves a line's vertices under the brush: direct vertex push, or displacement field | `EngineKind`, `engine/direct`, `engine/field` |
| Brush mode | what a stroke does: `AUTO`, `PUSH`, `SMOOTH`, `ERASE_FROM_END`, `CUT_AT_POINT` | `BrushMode` |
| Brush radius | the radius of the brush circle; it may follow the viewer's zoom | `PolylineWandParameters` |
| Falloff | how the push weakens from the brush center to its edge (direct engine) | `engine/direct/FalloffProfile` |
| Kernel | the weighting function of the displacement field | `engine/field/KernelType` |
| Densify | insert vertices into the line: locally during a stroke (both engines have their own settings), and when a two-point line is first converted to a polyline | `DirectVertexEngine`, `engine/field/ActiveRange`, `LineRoiPromoter` |
| Working polyline | the editable copy of the line during a stroke | `WorkingPolyline` |
| Local region | the part of the line near the brush that a stroke may change | `LocalRegion` |
| Endpoint erase | erasing from a line's end when the brush is near that end | `EndpointDetector`, `EndpointSide` |
| Commit | writing the working polyline back to the annotation, throttled during a stroke | `CommitThrottler` |

## Look-alikes that stay separate

| Pair | Difference |
|---|---|
| falloff / kernel | both weight by distance; falloff belongs to the direct engine, kernel to the displacement-field engine, and they are set separately |
| `PolylineWandParameters` / `PolylineWandPreferences` | the first holds the preference keys and their values; the second is the pane shown in QuPath's Preferences |

## Never change

Contracts with saved preferences. These keys have no `polylinewand.` prefix and live in
QuPath's shared preference node, so they stay exactly as written. Add to them; do not rename
or remove.

- **Preference keys** in `PolylineWandParameters`: `polylineWandEngineKind`,
  `polylineWandBrushMode`, `polylineWandBrushRadius`, `polylineWandRadiusFollowsZoom`,
  `polylineWandCursorEffectiveScale`, `polylineWandCommitThrottleMs`,
  `polylineWandEraseAtEndpoints`, `polylineWandEndpointEraseProximity`,
  `polylineWandLineConversionVertexCount`, `polylineWandEndStrokeSimplifyTolerance`,
  `polylineWandCursorOutlineColor`, `polylineWandLocalRegionRadiusMultiplier`,
  `polylineWandDirectFalloff`, `polylineWandDirectRadialBias`,
  `polylineWandDirectDensifyEnabled`, `polylineWandDirectDensifySpacingRatio`,
  `polylineWandDirectMaxInsertionsPerStroke`, `polylineWandDirectVelocityDamping`,
  `polylineWandDirectPixelSensitivityEnabled`, `polylineWandDirectPixelSensitivity`,
  `polylineWandFieldKernelType`, `polylineWandFieldKernelSigmaFraction`,
  `polylineWandFieldDisplacementStrength`, `polylineWandFieldDensifyDivisor`,
  `polylineWandFieldUseCatmullRomDensify`, `polylineWandFieldSelfIntersectionGuard`.
- **Enum constant names stored as preference values**: `EngineKind` (`DIRECT_VERTEX`,
  `DISPLACEMENT_FIELD`), `BrushMode` (`AUTO`, `PUSH`, `SMOOTH`, `ERASE_FROM_END`,
  `CUT_AT_POINT`), `CursorOutlineColor` (`THEME`, `RED`, `WHITE`, `BLACK`), `FalloffProfile`
  (`LINEAR`, `COSINE`, `GAUSSIAN`), `KernelType` (`GAUSSIAN`, `COSINE`, `LINEAR`).
- **Window titles** `Polyline Wand - Reset Preferences` and `Polyline Wand - Enter Value`:
  saved window positions are keyed on the title.

There is no scripting API class, no saved file, and no measurement or metadata is written; the
tool edits line annotations through QuPath's own objects.

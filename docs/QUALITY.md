# Build and quality notes / 制作与质检

## Creative workflow

1. Reuse the original chibi character turnaround as visual identity reference. Align the front pose, level eyes and correct accessories.
2. Draw each state as a separately generated transparent strip, preserving identity and attached props.
3. Check native alpha, pose separation, exact counts, silhouette, baseline and direction. Register original generated pixels while preserving alpha.
4. Develop four cardinal gaze anchors, then coherent eight-pose strips for each half-circle; keep the feet fixed and normalize the entire second source row to the first.
5. Assemble v2, render all previews directly from its cells, and run structural, quality and platform preflight checks.

## Verified result

- Official companion preflight: valid, v2 PNG, 1536×2288, 192×208 cells, 11 rows, correct counts, no structural errors.
- 57 animation + 16 gaze + 1 neutral = 74 populated cells; all unused cells transparent; no detected alpha holes.
- Actual exact encoded file: 3,691,554 bytes. SHA256: 4727a5cf8f47bff6a5aadb69e6ac21b371a83b866b89d650b12916a382034998.
- Jump: 39 px airborne lift; 1 px landing delta from idle baseline.
- Gaze registration: max center drift 3.5 px; max width ratio 1.106. Minor adjacent pose differences and three image-difference outliers reviewed; discrete sprite animation, not continuous skeletal rigging.
- Original star eyes, paired horns, two clips, tail and correct facing preserved. User reviewed final motion; pet creation and chat-avatar selection succeeded. Desktop companion selection is separate.

The repository includes release assets only; no private chat history, account data, tokens or internal tool code.

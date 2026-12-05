# Monipix AI Photo Editor — Specialized Workflows

## 1. E-Commerce Product Background & Distraction Cleanup

Use when turning a casual product snapshot into a clean storefront photo without altering product shape, colors, or labels.

1. **Upload first**: Always call `upload_source_photo` with the attached image or HTTPS URL to get a trusted `source_image_url`.
2. **Pick the exact mode**:
   - Use `mode: "change_background"` with `preserve_subject: true` to place the product onto a clean studio surface (e.g., matte warm stone, soft seamless cyclorama, or natural oak tabletop) with realistic contact shadows and spill light.
   - Use `mode: "remove_object"` when the existing scene is good and only clutter, wires, reflections, or bystanders need removal.
3. **Verify fidelity**: Always pass `source_image_url` and `mode` to `get_photo_edit_status` (honoring `pollAfterSeconds` and `nextAction`) so the Before/After slider lets the user verify packaging logos and edges before publishing.

## 2. In-Photo Typography & Portrait Relighting

Use when updating text on signs/packaging or adjusting lighting on a portrait while preserving identity.

1. **Editing text (`mode: "edit_text"`)**: Quote the exact replacement string in `instruction`, specify which sign or label to change, and instruct the model to preserve surrounding font style, perspective, and surface texture.
2. **Relighting & natural retouching (`mode: "relight_retouch"`)**: Keep `preserve_subject: true` and describe concrete lighting direction (e.g., "soft warm golden-hour window light from camera left with gentle natural fill") while keeping skin texture, pose, and clothing unchanged.
3. **Model selection**: Default to `nano-banana-2-1`; use `nano-banana-pro` for intricate typography edits or `seedream-5-5` when the user wants a lower-credit pass.

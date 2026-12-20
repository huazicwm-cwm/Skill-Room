# Reference locked visual edit

## Lock what each reference governs before you generate

- Open every original file, model and reference image yourself before you generate or edit, and write down what each one governs. A geometry model governs pose, skeleton, proportions and silhouette. A character original governs face, expression, eye construction, colour partition and material. A correct reference the user names overrides earlier attempts on the points it shows.

- List the invariants and the forbidden changes from those references before the first generation, covering pose and head direction, limb and tail placement, which regions are which colour, face and eyes, material and surface texture, and which parts must be present or absent in each view.

- Ask the user only when two references genuinely conflict on the same point, and name the conflict. Resolve everything the files already settle yourself, because the user gives final approval and does not do your quality checking.

- Render views directly from a supplied 3D model file when one exists, and use those renders to lock each view. Do not infer a multi view pose from one photo or from a generated image when the model itself can be turned and measured.

- Separate the components the user wants judged apart, such as body, accessory, clothing and the combined piece, and give each its own views. Keep a removed component fully out of the views that exclude it, with no part of it bleeding back in.

- Get one hero view right and approved by the user as the baseline before you produce the remaining views, then derive each remaining view from that baseline and the model. Do not generate a full set in parallel from a baseline that has not passed.

## Edit only the named scope

- Restate a spatial edit in words before you touch the image when direction could be read two ways. Name the panel by its position in the sheet, the part, the direction from the viewer's side and from the subject's side, the panel it should resemble, any scale factor, and everything that stays untouched. Wait for the user to confirm that reading when they asked for the restatement or when left and right are ambiguous.

- Change only the panel, view or region the user named, and composite the edited region back into the original canvas. Verify the untouched panels keep their original size, proportion and pixels, and never regenerate a whole sheet to fix one part of it.

- Mirror an approved counterpart for a symmetric part instead of regenerating both sides, then apply the exact scale the user states, such as 0.95 of the counterpart. Measure the result against the counterpart rather than judging the size by eye.

- Switch method when generation keeps drifting on an invariant. Render the geometry, crop or mirror an approved region, recolour masked regions, or composite from the original, instead of repeating the same prompt and hoping the face, colour or pose lands this time.

- State plainly which invariant the current tool cannot hold after repeated attempts, and what method you will use instead. Do not deliver a known mismatch as if it passed, and do not keep the user watching the same failure repeat.

## Self check side by side before delivery

- Place the candidate beside its governing reference at the same scale and orientation and compare them directly, region by region. Never check a candidate from memory of the reference, and never report it self checked from a glance at the candidate alone.

- Check pose height, head tilt and gaze direction, limb shape and placement, hands, feet and tail, silhouette and proportions against the model. Check colour partition region by region, including belly, back, ears and limbs, against the character original.

- Zoom into the face and check expression, eye shape, eye patch, pupil and highlight position against the original at the same crop. Check material and fur or surface texture at the same zoom, because a correct silhouette with the wrong face or material is still a failed likeness.

- Check each view for parts that should be visible, parts that occlusion hides, and extra blobs or growths that belong to nothing. Count the views delivered against the views requested, and name any view still missing instead of sending a partial set as complete.

- Fix every defect your own check finds before the user sees the image. Asking the user whether it looks right is not a check, and a defect the user has to point out means the check did not happen.

- Keep cross view identity consistent. The same character, colour partition, face and material must read across front, side, back, top and bottom views, with only the viewpoint changing.

## Present for final approval

- Deliver each view labelled by viewpoint and component, through a workspace attachment path the user can open, and confirm the images are visible.

- Say which reference governed the result and which invariants you verified, in a few plain lines. Name any remaining uncertainty honestly instead of claiming a match you did not verify.

- When the user asks for a print size, set the physical size in the file, verify the delivered pixel dimensions and resulting resolution, and state that resolution plainly. Enlarging the physical size does not add pixels, so never claim a larger print keeps the original sharpness when the pixel count is unchanged.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Build a one page invariant sheet from the references, with cropped details of face, hands, feet and colour regions, and check every candidate against that sheet.

- Keep the approved baseline and each approved panel as locked files, and derive later views and sizes from those files rather than regenerating them.

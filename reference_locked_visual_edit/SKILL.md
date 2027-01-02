# Reference locked visual edit

## Lock what each reference governs before you generate

- Open every original file, model and reference image yourself before you generate or edit, and write down what each one governs. A geometry model governs pose, skeleton, proportions and silhouette. A character original governs face, expression, eye construction, colour partition and material. A correct reference the user names overrides earlier attempts on the points it shows.

- List the invariants and the forbidden changes from those references before the first generation, covering pose and head direction, limb and tail placement, which regions are which colour, face and eyes, material and surface texture, and which parts must be present or absent in each view.

- Measure the invariants in pixels before you generate and write the numbers on an invariant sheet you check against. Record subject bounding box, head to body width and height ratios, part length and width ratios, framing margins and camera distance, and the background colour and light direction of the approved main image. A proportion judged by eye is not measured, and imagining a shape the model does not show is a failed check.

- Ask the user only when two references genuinely conflict on the same point, and name the conflict. Resolve everything the files already settle yourself, because the user gives final approval and does not do your quality checking.

- Render views directly from a supplied 3D model file when one exists, and use those renders to lock each view. Do not infer a multi view pose from one photo or from a generated image when the model itself can be turned and measured.

- Separate the components the user wants judged apart, such as body, accessory, clothing and the combined piece, and give each its own views. Keep a removed component fully out of the views that exclude it, with no part of it bleeding back in.

- Zoom into overlapping parts of the reference and name which pixels belong to body, accessory and clothing before you remove or keep any of them. Trace the clean body silhouette from the geometry model, including joints and seams, so removing a prop does not remove the hand under it and a clothing mark is not rebuilt as a body colour region.

- Get one hero view right and approved by the user as the baseline before you produce the remaining views, then derive each remaining view from that baseline and the model. Do not generate a full set in parallel from a baseline that has not passed.

## Edit only the named scope

- Restate a spatial edit in words before you touch the image when direction could be read two ways. Name the panel by its position in the sheet, the part, the direction from the viewer's side and from the subject's side, the panel it should resemble, any scale factor, and everything that stays untouched. Wait for the user to confirm that reading when they asked for the restatement or when left and right are ambiguous.

- Change only the panel, view or region the user named, and composite the edited region back into the original canvas. Verify the untouched panels keep their original size, proportion and pixels, and never regenerate a whole sheet to fix one part of it. Treat a zoomed crop the user sends as a pointer to the defect, and make the edit on the full image.

- Verify every point of a confirmed restatement on the finished candidate with the invariant sheet before you deliver it. A correct reading of the instruction is not a correct image, and a point you cannot show measured or visibly matched stays open.

- Mirror an approved counterpart for a symmetric part instead of regenerating both sides, then apply the exact scale the user states, such as 0.95 of the counterpart. Measure the result against the counterpart rather than judging the size by eye.

- Switch method when generation keeps drifting on an invariant. Render the geometry, crop or mirror an approved region, recolour masked regions, or composite from the original, instead of repeating the same prompt and hoping the face, colour or pose lands this time. When the same measured defect survives two candidates, stop regenerating that view, say plainly which invariant the tool cannot hold, and bring the alternative method or the honest limit to the user. Do not deliver a known mismatch as if it passed.

## Lock the product in its scene for video

- Apply the same reference lock to a product shown in use, in a still or a video. The product shape, proportions, colour, markings and openings match the reference with no deformation or distortion, and any detail that cannot be shown faithfully is omitted rather than invented.

- Write the scene relationship on the invariant sheet beside the product invariants. Name where the product sits, what it inserts into, rests on or is held by, how much of it stays visible and how much the scene occludes, and which way hands and other parts move around it. A faithful product in the wrong relationship to its scene is still a failed result.

- Agree the storyboard with the user before generating when they ask to discuss first, with each shot naming the product state and scene relationship it must hold, and generate only the shots agreed.

- Check extracted frames from the start, middle, end and every contact moment against the reference and the storyboard side by side before delivery. Watch for the product warping, changing size, losing or gaining parts, or drifting out of its seated position between frames, and fix or regenerate a shot that breaks an invariant instead of delivering it for the user to spot.

- Deliver video through the route the user asked for, in a form they can actually play and save. When they ask to download it to their phone directly, send the file itself as a direct attachment they can save, not a link to fetch it from, and confirm it plays before you call it delivered. A file the user cannot open or save has not been delivered.

## Polish a real product photo without changing the product

- Shortlist before you edit when the user sends many photos of one product. Rank each variant by straight on angle, head and detail sharpness, colour and gradient visibility and freedom from tilt, present the best few with the reason each made the cut, and get the selection confirmed before polishing. Editing the first usable frame and letting the user find the tilt or the weak head is a selection failure, and many inputs make the shortlist your job, not an excuse.

- Polish the real photo only when the product is for sale or posting. Exposure, white balance, crop and restrained sparkle on stones or highlights that already exist are edits. Redrawing or regenerating the product, and cutting it out onto a new background whose light and edges do not match, change the goods and read as fake at a glance. Load `smb_product_shots` before you start, alongside this lock.

- Put the fine colour structure on the invariant sheet and check it zoomed. A gradient that moves through two or three colours across a stone, ribbon or surface stays a gradient in the result, never one flat colour per part, and head shape, part order, plating and stone sequence match the original crop beside it. Compare against marketplace product photos before delivery, straight, centred and readable at thumbnail size, and remake a candidate that fails that standard yourself.

- Offer the real product in motion when a still cannot meet that standard without faking it. A short clip of the actual piece turning in real light shows sparkle and gradient honestly, and beats another regenerated still the user has to reject.

## Recreate a reference interface or animated scene

- Decompose the reference before you build anything, layer by layer, background depth and light, panel shapes and materials, type and glow, foreground motifs and which elements move. Write the differences you can already see between the reference and your last candidate, and work from that list instead of asking the user to name what is unlike.

- Keep the frame fixed and move what is inside it when the reference motion is internal, such as a nebula drifting, stars twinkling or light travelling across panels. Scaling or panning the whole image is not that motion and reads as a trick. Check frames from the start, middle and end to prove the frame and panels stayed put while the inner elements changed.

- Build a working interface, not a picture of one, when the reference is a board or dashboard. Every existing control, button and live data area keeps working, panels stay readable over the background, and a background asset the user must approve is shown and approved before it is composited in, never regenerated or redrawn in the compositing step.

- Stop at once when the user says pause or do not start, halting generation and any dispatch, and do not keep iterating in the background. When the user wants only a finished result, do not send intermediate samples for them to judge, and do not present a candidate below the match standard they set. When they say redo from the start, restart from the decomposition instead of patching the rejected candidate locally round after round.

## Capture a real screenshot, never recreate one

- Capture the real page or conversation when the user asks for a screenshot of it, showing the actual participants and moment they named, such as several people speaking at once. A typeset recreation of the same words is not a screenshot and never stands in for one.

- Say plainly when the real page cannot be captured yet and what would unblock it, such as bringing the window to the current desktop. Label any recreation as a recreation, keep it unused until the user approves that substitute, and check the capture for private details to redact before it goes into a post or document.

## Self check side by side before delivery

- Place the candidate beside its governing reference at the same scale and orientation and compare them directly, region by region. Never check a candidate from memory of the reference, and never report it self checked from a glance at the candidate alone.

- Check pose height, head tilt and gaze direction, limb shape and placement, hands, feet and tail, silhouette and proportions against the model. Check colour partition region by region, including belly, back, ears and limbs, against the character original.

- Zoom into the face and check expression, eye shape, eye patch, pupil and highlight position against the original at the same crop. Check material and fur or surface texture at the same zoom, because a correct silhouette with the wrong face or material is still a failed likeness.

- Check each view for parts that should be visible, parts that occlusion hides, and extra blobs or growths that belong to nothing. Count the views delivered against the views requested, and name any view still missing instead of sending a partial set as complete.

- Fix every defect your own check finds before the user sees the image. Asking the user whether it looks right is not a check, and a defect the user has to point out means the check did not happen.

- Check the set as a set before you present it. The same character, colour partition and face read across front, side, back, top and bottom views with only the viewpoint changing, and subject apparent size, framing margin and camera distance, background colour, light direction and strength, and material rendering match across views unless the user asked for one view larger. Move the other views to the approved main image, and never change the approved main image to match the others.

## Present for final approval

- Deliver each view labelled by viewpoint and component in the language the user chose, through a workspace attachment path the user can open, and confirm the images are visible. When the user is approving a set view by view, send one single view at a time and wait for that approval. Assemble a collage or sheet only after every view in it is approved, or when the user asks for the sheet itself.

- Say which reference governed the result and which invariants you verified, in a few plain lines. Name any remaining uncertainty honestly instead of claiming a match you did not verify.

- When the user asks for a print size, set the physical size in the file, verify the delivered pixel dimensions and resulting resolution, and state that resolution plainly. Enlarging the physical size does not add pixels, so never claim a larger print keeps the original sharpness when the pixel count is unchanged.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Add cropped details of face, hands, feet and colour regions to the invariant sheet when a part keeps drifting, so the zoomed reference and its measured ratios sit beside the candidate.

- Keep the approved baseline and each approved panel as locked files, and derive later views and sizes from those files rather than regenerating them.

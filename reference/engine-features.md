### Engine features: how to turn each on in any project

Every feature below is part of the engine, in every project: nothing has to be installed or copied. Scene-wide
settings are saved with each scene (a new scene starts with the defaults shown).

| Feature | Default | Editor | MCP | Game script |
|---|---|---|---|---|
| HDR, exposure, tonemapper | on, 0 EV, ACES | Window > Lighting > Camera | `lighting exposure= tonemap=` | `Lighting::SetExposure` |
| Sky and ambient light | on | Window > Lighting > Sky | `lighting sky= sky_color= ambient=` | `Lighting::SetSkyColor`, `SetAmbient` |
| Sun shadows (cascades, soft; cached far levels) | on (far levels off) | Window > Lighting > Sun Shadows; light Inspector "Shadows" | `lighting shadows= shadow_distance= shadow_resolution= shadow_softness= shadow_far_distance=` | — |
| Point / spot / area lights + shadows | — | GameObject > Light; Inspector "Shadows" | `create_entity kind="Point Light"`, `update_entity light={shadows:true}` | `Entity::SetLightColor/Intensity/Range` |
| Temporal AA | on | Window > Lighting > Camera > Temporal AA | `lighting taa=` | `Lighting::SetTemporalAA` |
| Renderer (D3D12 / Vulkan / D3D11 / D3D11On12) | D3D12 | Window > Lighting > Renderer | `lighting renderer=` | (project setting) |
| DLSS Frame Generation (2x, MFG 3x / 4x) | off | Window > Lighting > Camera > Frame Generation | `lighting frame_generation=` | `Lighting::SetFrameGeneration`, `Lighting::FrameGenerationMax` |
| FXAA | off | Window > Lighting > Camera > FXAA | `lighting fxaa=` | `Lighting::SetFxaa`, `Lighting::Fxaa` |
| DLSS / DLAA upscaler | off (TAA) | Window > Lighting > Camera > Upscaler | `lighting upscaler=` | `Lighting::SetUpscaler`, `Lighting::UpscalerAvailable` |
| Screen-space reflections | on | Window > Lighting > Camera > Screen Reflections | `lighting ssr=` | `Lighting::SetScreenSpaceReflections` |
| Auto exposure, bloom | off | Window > Lighting > Camera | `lighting auto_exposure=true bloom=true bloom_intensity=` | `Lighting::SetAutoExposure`, `SetBloom` |
| Art styles: oil paint, impasto, sponge, sharp cutoff, directional strokes, cross-hatch, stipple, contour ink, ink wash | none | Window > Lighting > Art Style; Artifacts > Art styles | `evoke id=art.<look>`, `lighting art_style= art_stroke= art_tone= art_color= art_outline= art_ink= art_paper= art_amount=` | `Lighting::SetPost("art_style", 1)` (0 none .. 9) |
| Film grain, halation, vignette, chromatic aberration, lens distortion, letterbox, sharpen | off | Window > Lighting > Film and Lens | `lighting grain= halation= vignette= chromatic_aberration= lens_distortion= letterbox= sharpen=` | `Lighting::SetPost("grain", 0.3f)` |
| Light cookies / gobos, IES profiles, textured area lights, flipbooks, beams in the fog | none; beams on with fog | Inspector > Light > Cookie / IES Profile / Volumetric | `update_entity light={cookie:"Assets/L/blinds.png", ies:"Assets/L/street.ies", cookie_frames:4, cookie_fps:4, volumetric:true}` | `Entity::SetCookieFrame`, `SetCookieFps`, `SetVolumetric` |
| Ray traced sun shadows and reflections (D3D12, DXR 1.1) | off | Window > Lighting | `lighting ray_tracing=full rt_reflect_roughness=0.45` | `Lighting::SetPost("ray_tracing", 3)` |
| Post quality tier (low / medium / high / ultra), A/B bypass, post debug views (velocity, coc, bloom, flares, reactive, clipping) | ultra | Window > Lighting > Debug; tier via `lighting` | `lighting post_quality=medium bypass=["bloom"] debug_view=coc` | `Lighting::SetPost("post_quality", 1)` |
| Post volumes (per-place / gameplay looks: any camera / post setting, priority, blend distance, weight) | — | Inspector > Add Component > Post Volume | `update_entity post_volume={size:[24,9,30], blend_distance:6, settings:{saturation:0.75}}` | `Entity::SetPostVolumeWeight` |
| Screen effects (damage, stun, impairment, wet lens, heat haze, flash, night vision / thermal; player scale) | off | Window > Lighting > Screen Effects | `lighting damage=0.6 vision_mode=thermal screen_effects=1` | `Lighting::SetPost("damage", .6f)` |
| HDR output (HDR10 / scRGB, paper white, peak, UI at paper white) | off | Window > Lighting > HDR Output | `lighting hdr_output=auto paper_white=200 peak_brightness=0`; test frame: `screenshot hdr_output=hdr10` | `Lighting::SetPost("hdr_output", 1)` |
| Lens flares (sun + brightest lights, streak) | off | Window > Lighting > Camera | `lighting lens_flares= flare_lights= flare_streak=` | `Lighting::SetPost("lens_flares", 1)` |
| Color grading (white balance, contrast, saturation, lift / gamma / gain, LUT, auto grade), lens dirt | neutral, off | Window > Lighting > Color Grading / Camera | `lighting white_balance= saturation= contrast= lift= gamma= gain= grade_lut= auto_grade= lens_dirt=` | `Lighting::SetPost("saturation", .5f)` |
| Depth of field (focus, auto focus, aperture blades) | off | Window > Lighting > Depth of Field | `lighting depth_of_field=true focus_distance= aperture= aperture_blades=` | `Lighting::SetPost("focus_distance", 3)` |
| Motion blur (shutter angle, camera share) | off | Window > Lighting > Motion Blur | `lighting motion_blur= motion_blur_camera=` | `Lighting::SetPost("motion_blur", 1)` |
| Camera model (aperture / ISO / shutter), metering | f/8, ISO 100, 180 deg (0 EV); average | Window > Lighting > Camera | `lighting aperture= iso= shutter_angle= sensor_width= metering=` | `Lighting::SetCamera`, `SetMetering` |
| Weather presets, rain/snow, wet/snowy surfaces, lightning, scheduler, weather zones | off | Window > Lighting > Weather; Create > Weather Zone | `lighting weather= precipitation= snowfall= wetness= snow_cover= lightning= strike= weather_schedule= weather_table=`; `update_entity weather_zone=` | `Weather::Set`, `SetPrecipitation`, `SetSurfaces`, `SetLightning`, `Strike`, `StrikeCount`, `ThunderCount`, `SetSchedule`, `SetWeight` |
| Weather events (showers and storms that form far off and come over) | none | Create > Weather Events; Inspector > Weather Events | `create_entity kind="Weather Events"`, `update_entity weather_events={...}`, `lighting weather_event={preset, arrive, from}` (Play) | `Weather::SendEvent`, `SendEventTo`, `StopEvent`, `LookForEvents`, `EventArrives`, `ThunderLoudness` |
| Water quality (scalability tiers) | high | Window > Lighting > Camera > Water Quality | `lighting water_quality=low\|medium\|high` | `Lighting::SetWaterQuality(0..2)`, `Lighting::WaterQuality` |
| Water bodies (Gerstner waves, Fresnel, absorption, foam; gameplay queries) | none | Create > Water; Inspector > Water | `create_entity kind=Water`, `update_entity water={...}` | `Water::At`, `Water::HeightAt`, `Water::IsUnderwater` |
| Volumetric clouds, cirrus, cloud shadows, wind | off (cirrus 0.3 shows once clouds or cirrus are used) | Window > Lighting > Clouds | `lighting sky_preset= clouds=true cloud_quality= cloud_coverage= cloud_type= cloud_layer= cloud_size= cloud_detail= cloud_seed= cirrus= cirrus_style= wind_speed= wind_direction=` | `Lighting::SetSkyPreset`, `SetCloudCoverage`, `SetCloudType`, `SetWind` |
| Physical sky, aerial perspective, stars, moon | off | Window > Lighting > Sky > Physical sky | `lighting physical_sky=true haze= aerial_scale= stars=` | `Lighting::SetPhysicalSky`, `SetHaze`, `SetStars` |
| Time of day (sun follows a clock) | off | Window > Lighting > Time of Day | `lighting time_of_day=true time= latitude= day_of_year= day_length=` | `Lighting::SetTimeOfDay`, `SetDayLength` |
| Sun direction by hand (turns the first directional light) | the light's rotation | select the Directional Light | `lighting sun_direction=[x,y,z]` (toward the sun; sets time_of_day off; the read-out is the sun as drawn) | rotate the light entity |
| Occlusion culling for the player camera | on | Scene view > Player culling (check from outside, in Play) | `lighting occlusion_culling=0\|1`; `screenshot player_culling=true`; `get_editor_state` `culling` | `Lighting::SetPost("occlusion_culling", 0)` |
| Volumetric fog, god rays | off | Window > Lighting > Fog | `lighting fog=true fog_density=` | `Lighting::SetFogDensity` |
| Reflection probes | none | GameObject > Reflection Probe | `create_entity kind="Reflection Probe"`, `update_entity probe={}` | — |
| Normal / height maps, PBR materials | — | Inspector material section | `set_material textures={...} metallic= roughness=` | — |
| Shader graphs | — | Assets > New Shader Graph; material "Shader Graph" | `write_shader_graph`, `set_material shader_graph=` | — |
| Layered materials, vertex paint (height blend, coat, tint / roughness / deposit, cavity, edge bands) | off | Inspector material > Layers; Mesh Renderer > Vertex Paint | `set_material layers=[...]`, `paint action=stroke\|fill\|clear\|get\|view` | — |
| High Contrast (accessibility) | off | Window > Lighting > Accessibility; Inspector Contrast Role | `lighting high_contrast=`, `update_entity contrast_role=` | `Lighting::SetHighContrast`, `SetContrastRole` |
| Terrain (generation, erosion, biomes, layered textures, caves, digging, sculpt / paint, saved digs, zones, replication) | none | Create > Terrain; Inspector > Terrain (brush); Add > Artifact > Terrain | `create_entity kind=Terrain`, `update_entity terrain={...}`, `terrain_edit`, `terrain_query`, `evoke terrain.procedural` | `Terrain::At`, `HeightAt`, `Raycast`, `Dig`, `DigTunnel`, `Fill`, `Save`, `Load`, `PolicyAt` |
| Vegetation (species placement, ecotopes, painted layers, GPU grass, wind, push / cut, felling, tiers) | a terrain | `update_entity vegetation={...}` on the terrain; Add > Artifact > Svarðr > Forest | `update_entity vegetation={...}`, `vegetation action=...` | `Vegetation::Push`, `Sweep`, `Cut`, `Gust`, `WindAt`, `Nearest`, `Damage`, `Set`, `Get` |
| Terrain zones (dig persistence per place) | — | Inspector > Add Component > Terrain Zone | `update_entity terrain_zone={radius, policy}` | `Terrain::PolicyAt` |
| Fluid box (3D fluid simulation in the sea) | off | Inspector > Add Component > Fluid Box | `update_entity fluid_box=16` | `Water::SetFluidBox` |
| Editable meshes (modelling) | — | Inspector mesh slot "Make Editable"; drag a `.tmesh` in | `model`, `create_mesh`, `read_mesh`, `edit_mesh`, `check_meshes`, `check_placement` | — |
| Visual scripts | — | Scripts > New Visual Script | `write_visual_script`, `compile_scripts` | (compiled to a script class) |
| Debug views (light count, cascades, water cascades / foam / CPU-vs-GPU error, clay, terrain slope / contours / drainage) | off | Window > Lighting > Debug | `lighting debug_view=` | — |
| Game UI (menus, HUD, options: documents of widgets) | none | Inspector > Add Component > UI Canvas | `ui_create_document`, `ui_add_widget`, `update_entity ui_canvas={document}` | `UI::Show`, `UI::SetValue`, `UI::Clicked` |
| Artifact links ("weather affects water", ...) | none; evoking adds the pairs the scene has | Project Graph: drag between artifact cards, click a link's label | `link action=list|add|set|remove|reset` | `Links::SetOn`, `Add`, `Remove`, `Get`, `Signal` |
| Play / stop / step | — | toolbar ▶ ❚❚ ⏭ | `play action=play|stop|pause|resume`, `advance_time` | — |

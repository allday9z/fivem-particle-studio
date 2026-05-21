# ⚡ FiveM Particle Studio

> จัดการ, ออกแบบ, preview 3D และ combine particle effects สำหรับ FiveM / GTA V

## Features

- **3D Preview** — Three.js render แบบ realtime, orbit camera, grid, axes
- **Particle Library** — GTA V PTFX 70+ รายการ, แบ่ง 9 categories
- **Inspector** — ปรับ position, rotation, scale, color, alpha, timing ทุกอย่าง
- **Particle Combiner** — รวม 2-10 particles เป็น named effect เดียว
- **6 Sim Types** — Spray, Burst, Ambient, Fire, Smoke, Sparks
- **Export Lua** — generate FiveM-ready Lua function อัตโนมัติ
- **Export JSON** — config format สำหรับ save/load
- **Export Resource** — ได้ fxmanifest.lua + script.lua พร้อม deploy
- **Presets** — save/load configs ใน localStorage
- **Share URL** — encode config ใน URL สำหรับ share
- **Import JSON** — import config จากไฟล์
- **Keyboard Shortcuts** — Space, R, G, A, Del, Ctrl+D
- **Camera Presets** — Perspective, Top, Front, Side

## Keyboard Shortcuts

| Key | Action |
|-----|--------|
| Space | Play / Pause |
| R | Reset camera |
| G | Toggle grid |
| A | Toggle axes |
| Delete | Delete selected layer |
| Ctrl+D | Duplicate layer |

## How to Use

1. เลือก particle จาก **Library** (ซ้าย)
2. Double-click หรือกด **+** เพื่อเพิ่มใน scene
3. ปรับ properties ใน **Inspector** (ขวา)
4. ดู preview ใน **3D viewport** (กลาง)
5. Export → **Lua** สำหรับใช้ใน FiveM resource

## Combiner

1. ไปที่ tab **Combiner** (ซ้าย)
2. ตั้งชื่อ combined effect
3. Drag particles จาก Library มาวาง หรือ double-click จาก Library ขณะอยู่ใน tab Combiner
4. ปรับ scale ของแต่ละ component
5. กด **Apply to Scene** → ทุก components ถูก add พร้อมกัน
6. Export เป็น Lua function เดียวที่ trigger ทุก components

## Lua Output Example

```lua
local my_explosion = {
    name = "my_explosion",
    components = {
        {
            dict     = "core",
            effect   = "exp_grd_grenade_smoke",
            position = vector3(0.00, 0.00, 0.00),
            scale    = 1.00,
            loop     = false,
            duration = 2000,
            networked = true,
        },
        {
            dict     = "core",
            effect   = "exp_grd_petrol",
            position = vector3(0.00, 0.50, 0.00),
            scale    = 1.50,
            loop     = false,
            networked = true,
        },
    }
}

function PlayMy_explosion(entity)
    for _, comp in ipairs(my_explosion.components) do
        _PlayComp(comp, entity)
    end
end
```

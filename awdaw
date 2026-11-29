--[[
  UI3R v12
  ─────────────────────────────────────────────────────────────
  Novedades vs v11
  · Núcleo único: 3 listeners globales de input + 1 ticker (antes ~40)
  · Arrastre y popups corregidos con UIScale (ya no se adelantan al cursor)
  · Dropdown: se cierra con su propio botón, un solo popup abierto, sigue al botón
  · UIStroke en botones = borde (ApplyStrokeMode.Border), nunca se recrean
  · Icono de Discord vía invite API + getcustomasset (Roblox no carga URLs externas)
  · Minimizar sin restos del panel superior; arrastrar la pastilla ya no abre la UI
  · Intro con el tema y acento guardados
  · Ajustes persistentes: tema, acento, fondo, tecla, escala, toggles, sliders, dropdowns
  · Toasts, tecla rebindable, escala de UI, matiz de acento, botones flotantes enlazados
  · API: getgenv().UI3R.Flags / .Bind(key, fn) / .Notify(txt) / .Unload()
  · Botones flotantes individuales (selección múltiple) + contador global EXECUTE TOTAL
]]

local Players          = game:GetService("Players")
local TweenService     = game:GetService("TweenService")
local RunService       = game:GetService("RunService")
local UserInputService = game:GetService("UserInputService")
local HttpService      = game:GetService("HttpService")
local GuiService       = game:GetService("GuiService")
local TextService      = game:GetService("TextService")
local lp               = Players.LocalPlayer

-- ══════════════════════════════════════════════════════
-- LIMPIEZA DE EJECUCIONES ANTERIORES + MAID
-- ══════════════════════════════════════════════════════
local genv = (getgenv and getgenv()) or _G
if genv.UI3R_Cleanup then pcall(genv.UI3R_Cleanup) end
for _, n in ipairs({ "UI3R", "UI3R_Intro" }) do
    local o = lp.PlayerGui:FindFirstChild(n)
    if o then o:Destroy() end
end

local Maid = { conns = {}, objs = {} }
function Maid.add(c) Maid.conns[#Maid.conns + 1] = c; return c end
function Maid.obj(o) Maid.objs[#Maid.objs + 1] = o; return o end
local function unload()
    for _, c in ipairs(Maid.conns) do pcall(function() c:Disconnect() end) end
    for _, o in ipairs(Maid.objs) do pcall(function() o:Destroy() end) end
    Maid.conns, Maid.objs = {}, {}
end
genv.UI3R_Cleanup = unload

-- ══════════════════════════════════════════════════════
-- NÚCLEO DE INPUT / TICKER  (una sola conexión por evento)
-- ══════════════════════════════════════════════════════
local Input = { Began = {}, Changed = {}, Ended = {} }
local function routeInput(list)
    return function(i, gp)
        for k = 1, #list do
            local f = list[k]
            if f then pcall(f, i, gp) end
        end
    end
end
Maid.add(UserInputService.InputBegan:Connect(routeInput(Input.Began)))
Maid.add(UserInputService.InputChanged:Connect(routeInput(Input.Changed)))
Maid.add(UserInputService.InputEnded:Connect(routeInput(Input.Ended)))

local Ticker = { list = {} }
function Ticker.add(f) Ticker.list[#Ticker.list + 1] = f; return f end
function Ticker.remove(f)
    for k, x in ipairs(Ticker.list) do
        if x == f then table.remove(Ticker.list, k); return end
    end
end
Maid.add(RunService.RenderStepped:Connect(function(dt)
    for k = 1, #Ticker.list do
        local f = Ticker.list[k]
        if f then pcall(f, dt) end
    end
end))

local function isPress(i)
    return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch
end
local function isMove(i)
    return i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch
end

-- ══════════════════════════════════════════════════════
-- CONFIG
-- ══════════════════════════════════════════════════════
local F = {   -- tipografías
    Title = Enum.Font.GothamBlack,
    Bold  = Enum.Font.GothamBold,
    Med   = Enum.Font.GothamMedium,
    Reg   = Enum.Font.Gotham,
    Mono  = Enum.Font.Code,
}

-- ── Biblioteca de iconos (rbxassetid) ──
local ICONS = {
    home='rbxassetid://10723407389',settings='rbxassetid://10734950309',user='rbxassetid://10747373176',
    users='rbxassetid://10747373426',shield='rbxassetid://10734951847',sword='rbxassetid://10734975486',
    swords='rbxassetid://10734975692',target='rbxassetid://10734977012',crosshair='rbxassetid://10709818534',
    eye='rbxassetid://10723346959',['eye-off']='rbxassetid://10723346871',zap='rbxassetid://10723345749',
    star='rbxassetid://10734966248',heart='rbxassetid://10723406885',activity='rbxassetid://10709752035',
    box='rbxassetid://10709782497',package='rbxassetid://10734909540',gift='rbxassetid://10723396402',
    gamepad='rbxassetid://10723395457',['gamepad-2']='rbxassetid://10723395215',joystick='rbxassetid://10723416527',
    cpu='rbxassetid://10709813383',database='rbxassetid://10709818996',server='rbxassetid://10734949856',
    wifi='rbxassetid://10747382504',['wifi-off']='rbxassetid://10747382268',bluetooth='rbxassetid://10709776655',
    globe='rbxassetid://10723404337',map='rbxassetid://10734886202',['map-pin']='rbxassetid://10734886004',
    navigation='rbxassetid://10734906744',compass='rbxassetid://10709811445',rocket='rbxassetid://10734934585',
    plane='rbxassetid://10734922971',car='rbxassetid://10709789810',bike='rbxassetid://10709775894',
    truck='rbxassetid://10747364031',palette='rbxassetid://10734910430',paintbrush='rbxassetid://10734910187',
    brush='rbxassetid://10709782758',pencil='rbxassetid://10734919691',edit='rbxassetid://10734883598',
    wand='rbxassetid://10747376565',sparkles='rbxassetid://10734965572',sun='rbxassetid://10734974297',
    moon='rbxassetid://10734897102',cloud='rbxassetid://10709806740',umbrella='rbxassetid://10747364971',
    flame='rbxassetid://10723376114',snowflake='rbxassetid://10734964600',droplet='rbxassetid://10723344432',
    wind='rbxassetid://10747382750',zoomIn='rbxassetid://10747384552',zoomOut='rbxassetid://10747384679',
    search='rbxassetid://10734943674',filter='rbxassetid://10723375128',sliders='rbxassetid://10734963400',
    maximize='rbxassetid://10734886735',minimize='rbxassetid://10734895698',volume='rbxassetid://10747376008',
    ['volume-x']='rbxassetid://10747375880',mic='rbxassetid://10734888864',['mic-off']='rbxassetid://10734888646',
    camera='rbxassetid://10709789686',image='rbxassetid://10723415040',film='rbxassetid://10723374981',
    video='rbxassetid://10747374938',music='rbxassetid://10734905958',headphones='rbxassetid://10723406165',
    radio='rbxassetid://10734931596',play='rbxassetid://10734923549',pause='rbxassetid://10734919336',
    stop='rbxassetid://10734972621',skip='rbxassetid://10734961809',rewind='rbxassetid://10734934347',
    ['repeat']='rbxassetid://10734933966',shuffle='rbxassetid://10734953451',download='rbxassetid://10723344270',
    upload='rbxassetid://10747366434',save='rbxassetid://10734941499',folder='rbxassetid://10723387563',
    file='rbxassetid://10723374641',clipboard='rbxassetid://10709799288',copy='rbxassetid://10709812159',
    trash='rbxassetid://10747362393',archive='rbxassetid://10709762233',inbox='rbxassetid://10723415335',
    mail='rbxassetid://10734885430',send='rbxassetid://10734943902',message='rbxassetid://10734888228',
    phone='rbxassetid://10734921524',bell='rbxassetid://10709775704',['bell-off']='rbxassetid://10709775320',
    calendar='rbxassetid://10709789505',clock='rbxassetid://10709805144',timer='rbxassetid://10734984606',
    alarm='rbxassetid://10709752630',watch='rbxassetid://10747376722',hourglass='rbxassetid://10723407498',
    lock='rbxassetid://10723434711',unlock='rbxassetid://10747366027',key='rbxassetid://10723416652',
    fingerprint='rbxassetid://10723375250',check='rbxassetid://10709790644',x='rbxassetid://10747384394',
    plus='rbxassetid://10734924532',minus='rbxassetid://10734896206',alert='rbxassetid://10709753149',
    info='rbxassetid://10723415903',help='rbxassetid://10723406988',ban='rbxassetid://10709798100',
    power='rbxassetid://10734930466',['power-off']='rbxassetid://10734930257',refresh='rbxassetid://10734933222',
    rotate='rbxassetid://10734940654',sync='rbxassetid://10734933056',loader='rbxassetid://10723434070',
    terminal='rbxassetid://10734982144',code='rbxassetid://10709810463',command='rbxassetid://10709811365',
    keyboard='rbxassetid://10723416765',mouse='rbxassetid://10734898592',monitor='rbxassetid://10734896881',
    laptop='rbxassetid://10723423881',tablet='rbxassetid://10734976394',smartphone='rbxassetid://10734963940',
    tv='rbxassetid://10747364593',speaker='rbxassetid://10734965419',printer='rbxassetid://10734930632',
    scan='rbxassetid://10734942565',battery='rbxassetid://10709774640',lightning='rbxassetid://10709805727',
    dollar='rbxassetid://10723343958',coins='rbxassetid://10709811110',wallet='rbxassetid://10747376205',
    cart='rbxassetid://10734952479',bag='rbxassetid://10734952273',tag='rbxassetid://10734976528',
    percent='rbxassetid://10734919919',trophy='rbxassetid://10747363809',medal='rbxassetid://10734887072',
    award='rbxassetid://10709769406',crown='rbxassetid://10709818626',gem='rbxassetid://10723396000',
    diamond='rbxassetid://10709819149',skull='rbxassetid://10734962068',ghost='rbxassetid://10723396107',
    bot='rbxassetid://10709782230',bug='rbxassetid://10709782845',puzzle='rbxassetid://10734930886',
    layers='rbxassetid://10723424505',layout='rbxassetid://10723425376',grid='rbxassetid://10723404936',
    list='rbxassetid://10723433811',menu='rbxassetid://10734887784',sidebar='rbxassetid://10734954301',
    columns='rbxassetid://10709811261',['table']='rbxassetid://10734976230',form='rbxassetid://10723387841',
    input='rbxassetid://10734982297',toggle='rbxassetid://10734985040',checkbox='rbxassetid://10709790537',
    gauge='rbxassetid://10723395708',ruler='rbxassetid://10734941018',scale='rbxassetid://10734941912',
    magnet='rbxassetid://10723435069',anchor='rbxassetid://10709761530',link='rbxassetid://10723426722',
    unlink='rbxassetid://10747365771',share='rbxassetid://10734950813',external='rbxassetid://10723346684',
    move='rbxassetid://10734900011',grab='rbxassetid://10723404472',hand='rbxassetid://10723405649',
    pointer='rbxassetid://10734929723',cursor='rbxassetid://10734898476',
    chevronDown='rbxassetid://10709790948',chevronUp='rbxassetid://10709791523',
    chevronRight='rbxassetid://10709791437',chevronLeft='rbxassetid://10709791281',
}

local CFG = {
    Title     = "UI3R",
    Author    = "By autor",
    Version   = "12.0",
    LogoColor = Color3.fromRGB(46, 48, 71),
    W = 780, H = 520,

    Backgrounds = {
        { name = "Fondo 1", id = "123710972506847" },
        { name = "Fondo 2", id = "102128371392151" },
        { name = "Fondo 3", id = "5478016641" },
        { name = "Fondo 4", id = "1453613365" },
        { name = "Fondo 5", id = "930579727" },
        { name = "Fondo 6", id = "145604125" },
    },
    BgIndex  = 1,
    BgAlpha  = 0.55,
    Theme    = "Blanco",
    PfpAsset = "rbxthumb://type=Asset&id=95250792057045&w=420&h=420",

    Accent    = Color3.fromRGB(90, 120, 255),
    ToggleKey = Enum.KeyCode.RightAlt,

    DiscordInvite    = "discord.gg/mdzcHjY7VS",
    DiscordWidgetURL = "https://discord.com/api/guilds/1552205485254512660/widget.json",
    DiscordGuildId   = "1552205485254512660",
    DiscordCardColor = "Auto",

    -- Contador global de ejecuciones (Cloudflare Worker, sin "/" al final)
    CounterURL = "https://ui3r-counter.arrepintiendosee.workers.dev",

    Tabs = {
        { id = "player",   label = "Player",   icon = "user"      },
        { id = "combat",   label = "Combat",   icon = "sword"     },
        { id = "killall",  label = "Kill All", icon = "skull"     },
        { id = "esp",      label = "ESP",      icon = "eye"       },
        { id = "visual",   label = "Visual",   icon = "sparkles"  },
        { id = "anims",    label = "Anims",    icon = "activity"  },
        { id = "sounds",   label = "Sounds",   icon = "headphones"},
        { id = "extra",    label = "Extra",    icon = "package"   },
        { id = "settings", label = "Settings", icon = "settings"  },
        { id = "credits",  label = "Credits",  icon = "star"      },
    },
    Credits = {
        Name      = "autor",
        Role      = "developer",
        Bio       = "Creando herramientas y UIs para Roblox.",
        Tags      = { "Scripter", "AHK", "UI" },
        Link      = "",
        CardColor = "Auto",
        Socials   = {
            { name = "YouTube", url = "" },
            { name = "GitHub",  url = "" },
        },
        -- Foto del banner (opcional, en este orden): UserId de Roblox del autor → busto del avatar;
        -- BannerId → imagen propia del banner; si faltan ambos se usa PfpAsset.
        UserId      = nil,
        -- Imágenes de la card del autor, cada una por asset id (solo el número, o rbxassetid://...):
        AvatarId    = "95250792057045",   -- círculo del perfil
        BannerId    = "123710972506847",   -- fondo del banner (cámbialo por tu imagen; debe ser distinta del avatar)
        BannerAsset = "",                  -- (compatibilidad) igual que BannerId
        Thanks = {
            { name = "Roblox",  role = "Plataforma y motor",           url = "roblox.com"  },
            { name = "Discord", role = "Widget e invitaciones en vivo", url = "discord.com" },
        },
    },
    Changelog = {
        { v = "12.0", date = "2026-11", items = {
            "Logo giratorio con aro de acento",
            "Búsqueda global en todas las pestañas",
            "Vista previa ESP 3D con avatar giratorio",
            "Vista previa 3D de partes objetivo",
            "Credits: banner con foto, estadísticas y changelog",
            "Ajuste Reducir animaciones en Settings",
            "Botones flotantes individuales y EXECUTE TOTAL",
        } },
    },
}

-- ══════════════════════════════════════════════════════
-- UTILIDADES DE EJECUTOR (HTTP, portapapeles, archivos)
-- ══════════════════════════════════════════════════════
local function httpRequest(opts)
    local req = (syn and syn.request) or (http and http.request) or http_request or request
    if not req then return nil end
    local ok, res = pcall(req, opts)
    if ok and type(res) == "table" then return res end
    return nil
end
local function fetchJson(url)
    local res = httpRequest({ Url = url, Method = "GET", Headers = { ["Accept"] = "application/json" } })
    if not res or res.StatusCode ~= 200 or type(res.Body) ~= "string" then return nil end
    local ok, d = pcall(function() return HttpService:JSONDecode(res.Body) end)
    if ok and type(d) == "table" then return d end
    return nil
end
local function copyText(s)
    local cb = setclipboard or toclipboard
    if not cb then return false end
    return (pcall(cb, s))
end
local function normUrl(u)
    if not u or u == "" then return nil end
    if string.match(u, "^https?://") then return u end
    return "https://" .. u
end
local function openLink(url)
    local opened = false
    pcall(function() GuiService:OpenBrowserWindow(url); opened = true end)
    return opened, copyText(url)
end
-- Descarga una imagen externa y la convierte en asset local (Roblox no carga URLs externas)
local function fileAsset(url, fname)
    local ca = getcustomasset or getsynasset
    if not (ca and writefile) then return nil end
    local res = httpRequest({ Url = url, Method = "GET" })
    if not res or res.StatusCode ~= 200 or type(res.Body) ~= "string" or #res.Body < 32 then return nil end
    if not pcall(writefile, fname, res.Body) then return nil end
    local ok, asset = pcall(ca, fname)
    if ok and asset then return asset end
    return nil
end

-- ══════════════════════════════════════════════════════
-- PALETAS (Blanco / Negro) + AJUSTES GUARDADOS
-- ══════════════════════════════════════════════════════
local Defs = {
    Blanco = {
        BG    = Color3.fromRGB(234, 237, 246),
        PANEL = Color3.fromRGB(221, 225, 238),
        CARD  = Color3.fromRGB(246, 247, 252),
        TEXT  = Color3.fromRGB(32,  35,  54),
        SUB   = Color3.fromRGB(104, 110, 138),
        STR   = Color3.fromRGB(200, 205, 224),
    },
    Negro = {
        BG    = Color3.fromRGB(7,   7,   10),
        PANEL = Color3.fromRGB(17,  17,  22),
        CARD  = Color3.fromRGB(23,  23,  29),
        TEXT  = Color3.fromRGB(240, 241, 248),
        SUB   = Color3.fromRGB(152, 155, 172),
        STR   = Color3.fromRGB(45,  46,  58),
    },
    LiquidGlass = {
        BG    = Color3.fromRGB(210, 220, 248),
        PANEL = Color3.fromRGB(228, 234, 255),
        CARD  = Color3.fromRGB(242, 245, 255),
        TEXT  = Color3.fromRGB(22,  28,  72),
        SUB   = Color3.fromRGB(90,  110, 185),
        STR   = Color3.fromRGB(170, 185, 235),
    },
}

local SAVE_FILE = "UI3R_settings.json"
local function loadSaved()
    local ok, data = pcall(function()
        if isfile and readfile and isfile(SAVE_FILE) then
            return HttpService:JSONDecode(readfile(SAVE_FILE))
        end
    end)
    return (ok and type(data) == "table") and data or {}
end
local Saved = loadSaved()
local function savedColor(t)
    if type(t) == "table" and tonumber(t[1]) and tonumber(t[2]) and tonumber(t[3]) then
        return Color3.fromRGB(math.clamp(t[1], 0, 255), math.clamp(t[2], 0, 255), math.clamp(t[3], 0, 255))
    end
end
local BANNER_STYLES = { Avatar = true, Aurora = true, Acento = true, Blanco = true, Negro = true, LiquidGlass = true }
local function validBanner(n) if BANNER_STYLES[n] then return n end end

local initTheme = Defs[Saved.Theme] and Saved.Theme or CFG.Theme
local P0 = Defs[initTheme]
-- La UI se construye directamente con el tema guardado (sin parpadeo)
local BG, PANEL, CARD, TEXT, SUB, STR = P0.BG, P0.PANEL, P0.CARD, P0.TEXT, P0.SUB, P0.STR
local ACC = savedColor(Saved.Accent) or CFG.Accent
local WHITE = Color3.new(1, 1, 1)

local Store = {
    BgId              = Saved.BgId and tostring(Saved.BgId) or nil,
    CreditsBanner     = validBanner(Saved.CreditsBanner),
    DiscordBanner     = validBanner(Saved.DiscordBanner),
    DiscordListHidden = (Saved.DiscordListHidden == true),
    Key               = type(Saved.Key) == "string" and Saved.Key or nil,
    Flags             = type(Saved.Flags) == "table" and Saved.Flags or {},
}
local Flags = Store.Flags

local Theme = { Name = initTheme, Roots = {}, L = {}, AccL = {}, Defs = Defs }
function Theme.Opp(n)
    if n == "Blanco" then return "Negro"
    elseif n == "Negro" then return "LiquidGlass"
    else return "Blanco" end
end

local saveToken = 0
local function saveNow()
    pcall(function()
        if not writefile then return end
        writefile(SAVE_FILE, HttpService:JSONEncode({
            Theme  = Theme.Name,
            Accent = { math.floor(ACC.R * 255 + .5), math.floor(ACC.G * 255 + .5), math.floor(ACC.B * 255 + .5) },
            BgId = Store.BgId, CreditsBanner = Store.CreditsBanner, DiscordBanner = Store.DiscordBanner,
            DiscordListHidden = Store.DiscordListHidden, Key = Store.Key, Flags = Flags,
        }))
    end)
end
local function saveSettings(instant)
    if instant then saveNow(); return end
    saveToken = saveToken + 1
    local t = saveToken
    task.delay(0.5, function() if t == saveToken then saveNow() end end)
end

local function colKey(c)
    return math.floor(c.R * 255 + .5) * 65536 + math.floor(c.G * 255 + .5) * 256 + math.floor(c.B * 255 + .5)
end

function Theme.set(name, fromLoad)
    local new = Defs[name]
    if not new then return end
    if name == Theme.Name and not fromLoad then return end
    local old = Defs[Theme.Name]
    local map = {}
    for k, c in pairs(old) do map[colKey(c)] = new[k] end
    BG, PANEL, CARD, TEXT, SUB, STR = new.BG, new.PANEL, new.CARD, new.TEXT, new.SUB, new.STR
    Theme.Name = name
    local function rm(inst, prop)
        local n = map[colKey(inst[prop])]
        if n then inst[prop] = n end
    end
    for _, root in ipairs(Theme.Roots) do
        for _, d in ipairs(root:GetDescendants()) do
            if d:IsA("GuiObject") then
                rm(d, "BackgroundColor3")
                if d:IsA("TextLabel") or d:IsA("TextButton") or d:IsA("TextBox") then rm(d, "TextColor3") end
                if d:IsA("ScrollingFrame") then rm(d, "ScrollBarImageColor3") end
            elseif d:IsA("UIStroke") then
                rm(d, "Color")
            end
        end
    end
    for _, f in ipairs(Theme.L) do pcall(f, fromLoad) end
    saveSettings()
end
function Theme.toggle() Theme.set(Theme.Name == "Blanco" and "Negro" or "Blanco") end

-- ══════════════════════════════════════════════════════
-- SISTEMA DE ACENTO REACTIVO
-- ══════════════════════════════════════════════════════
local AccentRefs, OnAccRefs, AccGrads = {}, {}, {}
local function regAcc(inst, prop)  AccentRefs[#AccentRefs + 1] = { i = inst, p = prop } end
local function regOn(inst, prop)   OnAccRefs[#OnAccRefs + 1] = { i = inst, p = prop } end
local function isLightCol(c) return (0.299 * c.R + 0.587 * c.G + 0.114 * c.B) > 0.8 end
local function onAcc() return isLightCol(ACC) and Color3.fromRGB(30, 30, 40) or WHITE end
local function accTextCol()
    if isLightCol(ACC) and Theme.Name == "Blanco" then return TEXT end
    return ACC
end
local function accSeq()
    local h, s, v = ACC:ToHSV()
    local c2 = Color3.fromHSV((h + 0.07) % 1, math.clamp(s * 0.8, 0, 1), math.clamp(v * 1.06, 0, 1))
    return ColorSequence.new(ACC, c2)
end
local function regGrad(g) AccGrads[#AccGrads + 1] = g; g.Color = accSeq() end
local function applyAcc()
    for _, r in ipairs(AccentRefs) do
        if r.i.Parent then r.i[r.p] = (r.p == "TextColor3") and accTextCol() or ACC end
    end
    for _, r in ipairs(OnAccRefs) do
        if r.i.Parent then r.i[r.p] = onAcc() end
    end
    for _, g in ipairs(AccGrads) do
        if g.Parent then g.Color = accSeq() end
    end
end
Theme.L[#Theme.L + 1] = function() applyAcc() end
local function setAccent(col)
    ACC = col
    applyAcc()
    for _, f in ipairs(Theme.AccL) do pcall(f) end
    saveSettings()
end

-- ══════════════════════════════════════════════════════
-- HELPERS DE UI
-- ══════════════════════════════════════════════════════
local function tw(i, t, p, s, d)
    local tr = TweenService:Create(i, TweenInfo.new(t, s or Enum.EasingStyle.Quad, d or Enum.EasingDirection.Out), p)
    tr:Play(); return tr
end
local BACK = Enum.EasingStyle.Back
local QUINT = Enum.EasingStyle.Quint

local function corner(p, r)
    local c = Instance.new("UICorner"); c.CornerRadius = UDim.new(0, r or 8); c.Parent = p; return c
end
-- Border = el trazo rodea el objeto (Contextual dibujaba el contorno del TEXTO en los botones)
local function stk(p, col, th)
    local s = Instance.new("UIStroke"); s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    s.Color = col; s.Thickness = th or 1; s.Parent = p; return s
end
local function fr(par, sz, pos, col, alp)
    local f = Instance.new("Frame"); f.Size = sz; f.Position = pos or UDim2.new(0, 0, 0, 0)
    f.BackgroundColor3 = col or WHITE; f.BackgroundTransparency = alp or 0
    f.BorderSizePixel = 0; f.Parent = par; return f
end
local function lbl(par, txt, sz, col, fnt, xa)
    local l = Instance.new("TextLabel"); l.Text = txt; l.TextSize = sz; l.TextColor3 = col
    l.Font = fnt or F.Med; l.BackgroundTransparency = 1
    l.TextXAlignment = xa or Enum.TextXAlignment.Left
    l.TextYAlignment = Enum.TextYAlignment.Center; l.Parent = par; return l
end
local function italic(l)
    pcall(function()
        l.FontFace = Font.new("rbxasset://fonts/families/GothamSSm.json", Enum.FontWeight.Medium, Enum.FontStyle.Italic)
    end)
end
local function press(b)
    local sc = b:FindFirstChildOfClass("UIScale") or Instance.new("UIScale")
    sc.Parent = b
    b.MouseButton1Down:Connect(function() tw(sc, .08, { Scale = 0.95 }) end)
    b.MouseButton1Up:Connect(function() tw(sc, .25, { Scale = 1 }, BACK) end)
    b.MouseLeave:Connect(function() tw(sc, .15, { Scale = 1 }) end)
    return sc
end
local function textW(txt, sz, fnt)
    local ok, v = pcall(function() return TextService:GetTextSize(txt, sz, fnt, Vector2.new(1000, 40)).X end)
    return (ok and v) or (#txt * sz * 0.62)
end
-- Convierte un asset id a imagen: acepta "123456", "rbxassetid://123456" o una URL rbxthumb/rbxasset ya armada.
local function imgSrc(v)
    v = tostring(v or "")
    if v == "" then return "" end
    if string.match(v, "^%d+$") then return "rbxthumb://type=Asset&id=" .. v .. "&w=420&h=420" end
    return v
end

-- Texto que se adapta al espacio: se encoge hasta minS y, si aún no cabe, se parte en 2 líneas.
-- Funciona también con texto dinámico (valores que cambian), a diferencia de medir una sola vez.
local function autoText(l, maxS, minS, align)
    l.TextScaled = true; l.TextWrapped = true
    local c = l:FindFirstChildOfClass("UITextSizeConstraint") or Instance.new("UITextSizeConstraint")
    c.MaxTextSize = maxS or l.TextSize; c.MinTextSize = minS or 8; c.Parent = l
    if align then l.TextXAlignment = align end
    return l
end
local function flash(b, txt, secs)
    b.Text = txt
    task.delay(secs or 1.6, function()
        if b.Parent and b.Text == txt then b.Text = b:GetAttribute("orig") or b.Text end
    end)
end

-- Estado compartido de la UI
local UI = {
    Open = true, Collapsed = false, Scale = 1, UserScale = 1,
    Gui = nil, Content = nil, Key = CFG.ToggleKey, Rebinding = nil,
}
do
    local nm = Store.Key
    if nm then
        local ok, kc = pcall(function() return Enum.KeyCode[nm] end)
        if ok and kc then UI.Key = kc end
    end
end

-- Toasts (la implementación real se asigna al construir la ventana)
local function Notify(txt, kind)
    if UI.NotifyImpl then UI.NotifyImpl(txt, kind) end
end

-- Flags: valores de los controles + enlaces (Bind) + callbacks pendientes al arrancar
local Controls, Bind, Pending, seenKeys = {}, {}, {}, {}
-- Índice de búsqueda: { f = card frame, t = texto en minúsculas, section = frame de sec() } — llenado por mkToggle/mkDropdown/mkSlider
local SearchIndex = {}
local CurrentSection = nil   -- última sec() creada; se asigna a cada control registrado después
local function flagKey(par, txt)
    local k = tostring(par.Name) .. ":" .. txt
    seenKeys[k] = (seenKeys[k] or 0) + 1
    if seenKeys[k] > 1 then k = k .. "#" .. seenKeys[k] end
    return k
end
local function fire(key, val)
    Flags[key] = val
    local l = Bind[key]
    if l then for _, f in ipairs(l) do task.spawn(f, val) end end
    saveSettings()
end
local function bindFlag(key, fn)
    Bind[key] = Bind[key] or {}
    table.insert(Bind[key], fn)
end

-- ══════════════════════════════════════════════════════
-- ARRASTRE (corregido con UIScale) — una sola lógica global
-- ══════════════════════════════════════════════════════
local Drag = { cur = nil }
local function makeDrag(target, handle, opt)
    opt = opt or {}
    local st = { moved = false }
    handle.InputBegan:Connect(function(i)
        if not isPress(i) then return end
        st.moved = false
        Drag.cur = {
            t = target, st = st, sx = i.Position.X, sy = i.Position.Y,
            pos = target.Position, ap = target.AbsolutePosition,
            inside = opt.inside, thr = opt.threshold or 0,
        }
    end)
    return st
end
Input.Changed[#Input.Changed + 1] = function(i)
    local d = Drag.cur
    if not d or not isMove(i) then return end
    local dx, dy = i.Position.X - d.sx, i.Position.Y - d.sy
    if not d.st.moved then
        if math.sqrt(dx * dx + dy * dy) < d.thr then return end
        d.st.moved = true
    end
    local vp = UI.Gui and UI.Gui.AbsoluteSize or Vector2.new(1280, 720)
    local sz = d.t.AbsoluteSize
    local nx, ny = d.ap.X + dx, d.ap.Y + dy
    if d.inside then
        nx = math.clamp(nx, 0, math.max(0, vp.X - sz.X)); ny = math.clamp(ny, 0, math.max(0, vp.Y - sz.Y))
    else
        nx = math.clamp(nx, 60 - sz.X, vp.X - 60); ny = math.clamp(ny, 0, vp.Y - 30)
    end
    local s = UI.Scale
    d.t.Position = UDim2.new(d.pos.X.Scale, d.pos.X.Offset + (nx - d.ap.X) / s,
                             d.pos.Y.Scale, d.pos.Y.Offset + (ny - d.ap.Y) / s)
end
local Sliding = nil
Input.Changed[#Input.Changed + 1] = function(i)
    if Sliding and isMove(i) then Sliding(i.Position.X, i.Position.Y) end
end
Input.Ended[#Input.Ended + 1] = function(i)
    if isPress(i) then Drag.cur = nil; Sliding = nil end
end

-- ══════════════════════════════════════════════════════
-- HOVER DE TARJETAS (un solo handler de mouse)
-- ══════════════════════════════════════════════════════
local HoverCards = {}
local function hoverFx(c, page, cy, barH)
    local st = c:FindFirstChildOfClass("UIStroke")
    local bar = fr(c, UDim2.new(0, 3, 0, 0), UDim2.new(0, 0, 0, cy), ACC, 0)
    bar.AnchorPoint = Vector2.new(0, 0.5); corner(bar, 2); regAcc(bar, "BackgroundColor3")
    HoverCards[#HoverCards + 1] = { f = c, bar = bar, st = st, page = page, h = barH, on = false }
end
Input.Changed[#Input.Changed + 1] = function(i)
    if i.UserInputType ~= Enum.UserInputType.MouseMovement then return end
    local x, y = i.Position.X, i.Position.Y
    local clip = UI.Content
    local cp, cs
    if clip then cp, cs = clip.AbsolutePosition, clip.AbsoluteSize end
    local active = UI.Open and not UI.Collapsed
    for idx = #HoverCards, 1, -1 do
        local h = HoverCards[idx]
        if not h.f.Parent then
            table.remove(HoverCards, idx)
        else
            local inside = false
            if active and h.page.Visible then
                local p, sz = h.f.AbsolutePosition, h.f.AbsoluteSize
                inside = x >= p.X and x <= p.X + sz.X and y >= p.Y and y <= p.Y + sz.Y
                if inside and cp then inside = y >= cp.Y and y <= cp.Y + cs.Y end
            end
            if inside ~= h.on then
                h.on = inside
                if inside then
                    tw(h.bar, .22, { Size = UDim2.new(0, 3, 0, h.h) }, BACK)
                    if h.st then tw(h.st, .15, { Color = ACC }) end
                else
                    tw(h.bar, .16, { Size = UDim2.new(0, 3, 0, 0) })
                    if h.st then tw(h.st, .15, { Color = STR }) end
                end
            end
        end
    end
end

-- ══════════════════════════════════════════════════════
-- DROPDOWN MANAGER (un popup abierto, posición corregida con UIScale)
-- ══════════════════════════════════════════════════════
local Dd = { cur = nil }
local function ddClose()
    local c = Dd.cur
    if not c then return end
    Dd.cur = nil
    tw(c.pop, .12, { Size = UDim2.new(0, c.w, 0, 0) })
    task.delay(.14, function() if Dd.cur ~= c then c.pop.Visible = false end end)
end
local function ddPlace(c)
    local s = UI.Scale
    local ap, asz = c.btn.AbsolutePosition, c.btn.AbsoluteSize
    local vp = UI.Gui.AbsoluteSize
    local below = (ap.Y + asz.Y + 4 + c.h * s) <= (vp.Y - 4)
    c.pop.AnchorPoint = Vector2.new(0, below and 0 or 1)
    c.pop.Position = UDim2.new(0, ap.X / s, 0, below and (ap.Y + asz.Y) / s + 4 or ap.Y / s - 4)
end
local function ddOpen(c)
    if Dd.cur and Dd.cur ~= c then ddClose() end
    Dd.cur = c
    c.w = c.btn.AbsoluteSize.X / UI.Scale
    c.pop.Size = UDim2.new(0, c.w, 0, 0)
    ddPlace(c); c.pop.Visible = true
    tw(c.pop, .18, { Size = UDim2.new(0, c.w, 0, c.h) }, BACK)
end
Ticker.add(function()
    local c = Dd.cur
    if not c then return end
    if not c.page.Visible or not UI.Open or UI.Collapsed then ddClose(); return end
    local ap, cs = c.btn.AbsolutePosition, UI.Content
    if cs then
        local cp, csz = cs.AbsolutePosition, cs.AbsoluteSize
        if ap.Y < cp.Y - 4 or ap.Y > cp.Y + csz.Y then ddClose(); return end
    end
    ddPlace(c)
end)
Input.Began[#Input.Began + 1] = function(i)
    local c = Dd.cur
    if not c or not isPress(i) then return end
    local x, y = i.Position.X, i.Position.Y
    local function inside(o)
        local p, s = o.AbsolutePosition, o.AbsoluteSize
        return x >= p.X and x <= p.X + s.X and y >= p.Y and y <= p.Y + s.Y
    end
    -- el clic sobre su propio botón lo maneja el botón (alterna abrir/cerrar)
    if inside(c.pop) or inside(c.btn) then return end
    ddClose()
end

-- Tecla de abrir/cerrar (y captura al reasignarla)
Input.Began[#Input.Began + 1] = function(i, gp)
    if UI.Rebinding then
        if i.UserInputType == Enum.UserInputType.Keyboard then
            local r = UI.Rebinding; UI.Rebinding = nil
            if i.KeyCode ~= Enum.KeyCode.Escape then
                UI.Key = i.KeyCode; Store.Key = i.KeyCode.Name; saveSettings()
            end
            if r then r() end
        end
        return
    end
    if gp then return end
    if i.KeyCode == UI.Key and UI.Toggle then UI.Toggle() end
end

-- ══════════════════════════════════════════════════════
-- WIDGETS
-- ══════════════════════════════════════════════════════
local FeatureCount = 0

-- Estadísticas de sesión y control central de animaciones infinitas ("Reducir animaciones")
local Stats = { t0 = os.clock(), activations = 0 }
local Motion = { off = false, tweens = {} }
local Groups = {}   -- [frame del grupo] = { set(bool), isOpen() }
function Motion.loop(inst, info, goal)
    local t = TweenService:Create(inst, info, goal)
    Motion.tweens[#Motion.tweens + 1] = t
    if not Motion.off then t:Play() end
    return t
end
function Motion.set(v)
    Motion.off = (v == true)
    for _, t in ipairs(Motion.tweens) do
        pcall(function() if Motion.off then t:Pause() else t:Play() end end)
    end
end

-- ── Glass cards: efecto iOS liquid glass en todos los temas ──
-- Sin cambios de color — solo transparencia, highlight blanco superior y borde sutil.
local GlassCards = {}  -- { f=frame, s=stroke, hi=highlight }

--[[
  Parámetros por tema:
    bgAlpha  : transparencia del fondo de la card (cuánto se ve el bg detrás)
    strokeCol: color del borde
    strokeAlp: transparencia del borde
    hiAlp    : transparencia del highlight blanco superior
]]
local GLASS_PARAMS = {
    Blanco      = { bgAlpha = 0.38, strokeCol = Color3.new(1,1,1), strokeAlp = 0.55, hiAlp = 0.70 },
    Negro       = { bgAlpha = 0.45, strokeCol = Color3.new(1,1,1), strokeAlp = 0.72, hiAlp = 0.82 },
    LiquidGlass = { bgAlpha = 0.42, strokeCol = Color3.new(1,1,1), strokeAlp = 0.50, hiAlp = 0.65 },
}

local function glassParams() return GLASS_PARAMS[Theme.Name] or GLASS_PARAMS.Blanco end

local function applyGlassCards()
    local p = glassParams()
    for _, entry in ipairs(GlassCards) do
        if entry.f.Parent then
            entry.f.BackgroundTransparency = p.bgAlpha
            entry.s.Color       = p.strokeCol
            entry.s.Transparency = p.strokeAlp
            entry.s.Thickness   = 1
            if entry.hi then
                entry.hi.BackgroundTransparency = p.hiAlp
            end
        end
    end
end
Theme.L[#Theme.L + 1] = function() applyGlassCards() end

local function card(par, h)
    local c = fr(par, UDim2.new(1, -20, 0, h or 44), nil, CARD, 0)
    corner(c, 10)
    local p = glassParams()
    c.BackgroundTransparency = p.bgAlpha

    -- borde blanco sutil (sin color de acento, solo blanco puro)
    local cs = Instance.new("UIStroke")
    cs.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
    cs.Color = p.strokeCol; cs.Transparency = p.strokeAlp; cs.Thickness = 1
    cs.Parent = c

    -- highlight blanco en la franja superior (simula reflexión de luz como iOS)
    local hi = fr(c, UDim2.new(1, -2, 0, 1), UDim2.new(0, 1, 0, 1), WHITE, p.hiAlp)
    corner(hi, 10)
    local hiG = Instance.new("UIGradient")
    hiG.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0,   0.0),
        NumberSequenceKeypoint.new(0.5, 0.2),
        NumberSequenceKeypoint.new(1,   0.0),
    })
    hiG.Parent = hi

    GlassCards[#GlassCards + 1] = { f = c, s = cs, hi = hi }
    return c
end

-- icon: key opcional de ICONS. Si se pasa, reemplaza el rombo por el ícono tintado con el acento.
local function sec(par, txt, icon)
    local r = fr(par, UDim2.new(1, 0, 0, 28), nil, WHITE, 1)
    if icon and ICONS[icon] then
        local ic = Instance.new("ImageLabel")
        ic.Image = ICONS[icon]; ic.ImageColor3 = ACC
        ic.BackgroundTransparency = 1; ic.ScaleType = Enum.ScaleType.Fit
        ic.Size = UDim2.new(0, 13, 0, 13); ic.Position = UDim2.new(0, 14, 0.5, -6.5)
        ic.Parent = r; regAcc(ic, "ImageColor3")
    else
        local dia = fr(r, UDim2.new(0, 6, 0, 6), UDim2.new(0, 16, 0.5, -4), ACC, 0)
        dia.Rotation = 45; regAcc(dia, "BackgroundColor3")
    end
    local l = lbl(r, txt:upper(), 10, ACC, F.Bold)
    l.Size = UDim2.new(1, -48, 1, -4); l.Position = UDim2.new(0, 30, 0, 0); regAcc(l, "TextColor3")
    autoText(l, 10, 7)
    local line = fr(r, UDim2.new(1, -32, 0, 1), UDim2.new(0, 16, 1, -2), STR, 0)
    local g = Instance.new("UIGradient")
    g.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(0.6, 0.1), NumberSequenceKeypoint.new(1, 1) })
    g.Parent = line
    CurrentSection = r
    r:SetAttribute("UI3RSec", txt); r:SetAttribute("UI3RIcon", icon or "")
    return r
end

-- Aparición escalonada con escala (se repite al abrir la pestaña)
local function newIntro(page)
    local list = {}
    local function add(inst)
        local sc = inst:FindFirstChildOfClass("UIScale") or Instance.new("UIScale")
        sc.Parent = inst; list[#list + 1] = sc; return sc
    end
    local function play()
        for k, sc in ipairs(list) do
            sc.Scale = 0.85
            task.delay((k - 1) * 0.045, function()
                if sc.Parent then tw(sc, .35, { Scale = 1 }, BACK) end
            end)
        end
    end
    page:GetPropertyChangedSignal("Visible"):Connect(function() if page.Visible then play() end end)
    return add
end

-- Chip de estadística (icono + etiqueta + valor)
-- icon: key de ICONS (string) o asset id directo ("rbxassetid://...")
local function mkChip(row, idx, n, icon, tag, val, add)
    local c = fr(row, UDim2.new(1 / n, -8, 1, 0), UDim2.new((idx - 1) / n, 0, 0, 0), PANEL, 0)
    corner(c, 8); local s = stk(c, STR, 1)
    local assetId = ICONS[icon] or (icon:find("rbxassetid") and icon) or ""
    local ic = Instance.new("ImageLabel")
    ic.Image = assetId; ic.ImageColor3 = ACC
    ic.BackgroundTransparency = 1; ic.ScaleType = Enum.ScaleType.Fit
    ic.Size = UDim2.new(0, 14, 0, 14); ic.Position = UDim2.new(0, 10, 0, 7)
    ic.Parent = c; regAcc(ic, "ImageColor3")
    local tg = lbl(c, tag, 9, SUB, F.Bold)
    tg.Size = UDim2.new(1, -36, 0, 14); tg.Position = UDim2.new(0, 30, 0, 7)
    autoText(tg, 9, 6)
    local v = lbl(c, val, 15, TEXT, F.Bold)
    v.Size = UDim2.new(1, -20, 1, -28); v.Position = UDim2.new(0, 10, 0, 24)
    autoText(v, 15, 8)
    if add then add(c) end
    c.MouseEnter:Connect(function() tw(c, .12, { BackgroundColor3 = CARD }); tw(s, .12, { Color = ACC }) end)
    c.MouseLeave:Connect(function() tw(c, .12, { BackgroundColor3 = PANEL }); tw(s, .12, { Color = STR }) end)
    return v
end

-- Botón en tarjeta
local function mkButton(par, text, primary, cb)
    local c = card(par, 44)
    local b = Instance.new("TextButton"); b.Text = text; b.AutoButtonColor = false
    b.Font = primary and F.Bold or F.Med; b.TextSize = 12
    b.Size = UDim2.new(1, -20, 0, 32); b.Position = UDim2.new(0, 10, 0.5, -16); b.Parent = c
    corner(b, 8); press(b)
    do local pd = Instance.new("UIPadding"); pd.PaddingLeft = UDim.new(0, 8); pd.PaddingRight = UDim.new(0, 8); pd.Parent = b end
    autoText(b, 12, 8)
    if primary then
        b.BackgroundColor3 = ACC; b.TextColor3 = onAcc()
        regAcc(b, "BackgroundColor3"); regOn(b, "TextColor3")
        b.MouseEnter:Connect(function() tw(b, .1, { BackgroundTransparency = 0.15 }) end)
        b.MouseLeave:Connect(function() tw(b, .1, { BackgroundTransparency = 0 }) end)
    else
        b.BackgroundColor3 = PANEL; b.TextColor3 = TEXT
        local s = stk(b, STR, 1)
        b.MouseEnter:Connect(function() tw(b, .1, { BackgroundColor3 = STR }); tw(s, .1, { Color = ACC }) end)
        b.MouseLeave:Connect(function() tw(b, .1, { BackgroundColor3 = PANEL }); tw(s, .1, { Color = STR }) end)
    end
    b:SetAttribute("orig", text)
    b.MouseButton1Click:Connect(function() if cb then cb(b) end end)
    return b
end

-- ── Toggle ──
-- icon: key opcional de ICONS, se muestra antes del label
local function mkToggle(par, txt, def, cb, icon)
    FeatureCount = FeatureCount + 1
    local key = flagKey(par, txt)
    local val = def or false
    if type(Flags[key]) == "boolean" and Flags[key] ~= val then
        val = Flags[key]
        if cb then local v = val; Pending[#Pending + 1] = function() cb(v) end end
    end
    local c = card(par, 44); hoverFx(c, par, 22, 22)
    local iconW = 0
    if icon and ICONS[icon] then
        iconW = 22
        local ic = Instance.new("ImageLabel")
        ic.Image = ICONS[icon]; ic.ImageColor3 = SUB
        ic.BackgroundTransparency = 1; ic.ScaleType = Enum.ScaleType.Fit
        ic.Size = UDim2.new(0, 14, 0, 14); ic.Position = UDim2.new(0, 14, 0.5, -7)
        ic.Parent = c
        Theme.L[#Theme.L + 1] = function() ic.ImageColor3 = SUB end
    end
    local l = lbl(c, txt, 13, TEXT, F.Med)
    l.Size = UDim2.new(1, -84 - iconW, 1, -8); l.Position = UDim2.new(0, 14 + iconW, 0, 4)
    autoText(l, 13, 9)
    local track = fr(c, UDim2.new(0, 44, 0, 24), UDim2.new(1, -56, 0.5, -12), val and ACC or STR, 0)
    corner(track, 12)
    local knob = fr(track, UDim2.new(0, 20, 0, 20), UDim2.new(0, 2, 0.5, -10), WHITE, 0)
    corner(knob, 10); stk(knob, STR, 1)
    local ov = Instance.new("TextButton"); ov.Text = ""; ov.BackgroundTransparency = 1
    ov.Size = UDim2.new(1, 0, 1, 0); ov.Parent = c
    local function ref(a)
        local kx = val and UDim2.new(1, -22, 0.5, -10) or UDim2.new(0, 2, 0.5, -10)
        if a then
            tw(knob, .22, { Position = kx }, BACK); tw(track, .18, { BackgroundColor3 = val and ACC or STR })
        else
            knob.Position = kx; track.BackgroundColor3 = val and ACC or STR
        end
    end
    ref(false)
    Theme.AccL[#Theme.AccL + 1] = function() track.BackgroundColor3 = val and ACC or STR end
    local obj = { key = key }
    function obj.Get() return val end
    function obj.Set(v, silent)
        v = v and true or false
        if v == val then return end
        val = v; ref(true)
        if val then Stats.activations = Stats.activations + 1 end
        fire(key, val)
        if cb and not silent then cb(val) end
    end
    Controls[key] = obj
    ov.MouseButton1Click:Connect(function() obj.Set(not val) end)
    SearchIndex[#SearchIndex + 1] = { f = c, t = txt:lower(), section = CurrentSection }
    return obj
end

-- ── Slider (clic o arrastre, valor editable) ──
local function mkSlider(par, txt, mn, mx, def, cb, fmt, noSave)
    FeatureCount = FeatureCount + 1
    local key = flagKey(par, txt)
    local val = def
    if tonumber(Flags[key]) and not noSave then
        local sv = math.clamp(tonumber(Flags[key]), mn, mx)
        if sv ~= def and cb then Pending[#Pending + 1] = function() cb(sv) end end
        val = sv
    end
    fmt = fmt or function(v) return math.floor(v + 0.5) end
    local c = card(par, 56); hoverFx(c, par, 28, 28)
    local l = lbl(c, txt, 13, TEXT)
    l.Size = UDim2.new(1, -100, 0, 24); l.Position = UDim2.new(0, 14, 0, 3)
    autoText(l, 13, 9)
    local vl = Instance.new("TextBox"); vl.Text = tostring(fmt(val)); vl.Font = F.Mono; vl.TextSize = 12
    vl.TextColor3 = accTextCol(); vl.BackgroundTransparency = 1; vl.ClearTextOnFocus = false
    vl.TextXAlignment = Enum.TextXAlignment.Right; vl.Size = UDim2.new(0, 64, 0, 24)
    vl.Position = UDim2.new(1, -78, 0, 3); vl.Parent = c; regAcc(vl, "TextColor3")
    local tbg = fr(c, UDim2.new(1, -28, 0, 6), UDim2.new(0, 14, 0, 39), STR, 0); corner(tbg, 3)
    local frac0 = (val - mn) / (mx - mn)
    local tf = fr(tbg, UDim2.new(frac0, 0, 1, 0), nil, WHITE, 0); corner(tf, 3)
    local g = Instance.new("UIGradient"); g.Parent = tf; regGrad(g)
    local kn = fr(tbg, UDim2.new(0, 14, 0, 14), UDim2.new(frac0, -7, 0.5, -7), WHITE, 0)
    corner(kn, 7); stk(kn, STR, 1)
    local knSc = Instance.new("UIScale"); knSc.Parent = kn
    local function setVal(v, doFire)
        val = math.clamp(v, mn, mx)
        local a = (val - mn) / (mx - mn)
        vl.Text = tostring(fmt(val))
        tf.Size = UDim2.new(a, 0, 1, 0); kn.Position = UDim2.new(a, -7, 0.5, -7)
        if doFire then
            if not noSave then fire(key, val) end
            if cb then cb(val) end
        end
    end
    local function fromX(x)
        local ap, as = tbg.AbsolutePosition, tbg.AbsoluteSize
        setVal(mn + (mx - mn) * math.clamp((x - ap.X) / as.X, 0, 1), true)
    end
    local hit = Instance.new("TextButton"); hit.Text = ""; hit.BackgroundTransparency = 1
    hit.Size = UDim2.new(1, -20, 0, 26); hit.Position = UDim2.new(0, 10, 0, 29); hit.Parent = c
    hit.InputBegan:Connect(function(i)
        if isPress(i) then
            Sliding = fromX; fromX(i.Position.X); tw(knSc, .1, { Scale = 1.25 })
        end
    end)
    Input.Ended[#Input.Ended + 1] = function(i)
        if isPress(i) then tw(knSc, .15, { Scale = 1 }) end
    end
    vl.FocusLost:Connect(function()
        local n = tonumber(string.match(vl.Text, "%-?%d+%.?%d*"))
        if n then setVal(n, true) else vl.Text = tostring(fmt(val)) end
    end)
    local obj = { key = key }
    function obj.Get() return val end
    function obj.Set(v) setVal(v, false) end
    Controls[key] = obj
    SearchIndex[#SearchIndex + 1] = { f = c, t = txt:lower(), section = CurrentSection }
    return obj
end

-- ── Dropdown ──
-- icon: key de ICONS opcional, muestra un ImageLabel antes del label
local function mkDropdown(par, txt, opts, def, cb, icon)
    FeatureCount = FeatureCount + 1
    local key = flagKey(par, txt)
    local sel = def or 1
    local sv = tonumber(Flags[key])
    if sv and opts[sv] then
        if sv ~= sel and cb then local o = opts[sv]; Pending[#Pending + 1] = function() cb(sv, o) end end
        sel = sv
    end
    local c = card(par, 44); hoverFx(c, par, 22, 22)
    -- ícono opcional al lado izquierdo del label
    local iconW = 0
    if icon and ICONS[icon] then
        iconW = 22
        local ic = Instance.new("ImageLabel")
        ic.Image = ICONS[icon]; ic.ImageColor3 = SUB
        ic.BackgroundTransparency = 1; ic.ScaleType = Enum.ScaleType.Fit
        ic.Size = UDim2.new(0, 14, 0, 14)
        ic.Position = UDim2.new(0, 14, 0.5, -7)
        ic.Parent = c
        Theme.L[#Theme.L + 1] = function() ic.ImageColor3 = SUB end
    end
    local l = lbl(c, txt, 13, TEXT)
    l.Size = UDim2.new(0.42, -iconW, 1, -8)
    l.Position = UDim2.new(0, 14 + iconW, 0, 4)
    autoText(l, 13, 9)
    local btn = Instance.new("TextButton"); btn.Text = ""
    btn.Font = F.Med; btn.TextSize = 11; btn.TextColor3 = TEXT
    btn.BackgroundColor3 = PANEL; btn.Size = UDim2.new(0.52, 0, 0, 28)
    btn.Position = UDim2.new(0.46, 0, 0.5, -14); btn.AutoButtonColor = false; btn.Parent = c
    corner(btn, 7)
    local bs = stk(btn, STR, 1)
    -- label de opción seleccionada
    local selLbl = lbl(btn, opts[sel] or "", 11, TEXT, F.Med)
    selLbl.Size = UDim2.new(1, -26, 1, 0); selLbl.Position = UDim2.new(0, 10, 0, 0)
    selLbl.TextXAlignment = Enum.TextXAlignment.Left
    autoText(selLbl, 11, 8)
    -- chevron como ImageLabel
    local chev = Instance.new("ImageLabel")
    chev.Image = ICONS["chevronDown"] or ""; chev.ImageColor3 = SUB
    chev.BackgroundTransparency = 1; chev.ScaleType = Enum.ScaleType.Fit
    chev.Size = UDim2.new(0, 10, 0, 10); chev.Position = UDim2.new(1, -18, 0.5, -5)
    chev.Parent = btn
    btn.MouseEnter:Connect(function() tw(bs, .1, { Color = ACC }); tw(chev, .1, { ImageColor3 = ACC }) end)
    btn.MouseLeave:Connect(function() tw(bs, .1, { Color = STR }); tw(chev, .1, { ImageColor3 = SUB }) end)

    local popH = math.min(#opts * 30 + 6, 212)
    local pop = Instance.new("ScrollingFrame"); pop.Visible = false
    pop.BackgroundColor3 = CARD; pop.BorderSizePixel = 0; pop.Size = UDim2.new(0, 160, 0, 0)
    pop.ZIndex = 30; pop.ScrollBarThickness = 3; pop.CanvasSize = UDim2.new(0, 0, 0, 0)
    pop.AutomaticCanvasSize = Enum.AutomaticSize.Y; pop.ScrollingDirection = Enum.ScrollingDirection.Y
    pop.Parent = UI.Gui; corner(pop, 9); stk(pop, STR, 1); regAcc(pop, "ScrollBarImageColor3")
    local pp = Instance.new("UIPadding"); pp.PaddingTop = UDim.new(0, 3); pp.PaddingBottom = UDim.new(0, 3)
    pp.PaddingLeft = UDim.new(0, 3); pp.PaddingRight = UDim.new(0, 3); pp.Parent = pop
    local pl = Instance.new("UIListLayout"); pl.SortOrder = Enum.SortOrder.LayoutOrder
    pl.Padding = UDim.new(0, 2); pl.Parent = pop

    local rec = { btn = btn, pop = pop, h = popH, page = par, w = 160 }
    local rows = {}
    local function paint()
        for k, ob in ipairs(rows) do
            ob.TextColor3 = (k == sel) and accTextCol() or TEXT
            ob.Font = (k == sel) and F.Bold or F.Med
        end
    end
    local function setSel(i, doFire)
        sel = i; selLbl.Text = opts[i] or ""; paint()
        if doFire then
            fire(key, i)
            if cb then cb(i, opts[i]) end
        end
    end
    for k, opt in ipairs(opts) do
        local ob = Instance.new("TextButton"); ob.Text = opt
        ob.Font = F.Med; ob.TextSize = 11; ob.TextColor3 = TEXT
        ob.BackgroundColor3 = PANEL; ob.BackgroundTransparency = 1
        ob.Size = UDim2.new(1, 0, 0, 28); ob.TextXAlignment = Enum.TextXAlignment.Center
        ob.AutoButtonColor = false; ob.LayoutOrder = k; ob.ZIndex = 31; ob.Parent = pop
        corner(ob, 6); rows[k] = ob
        do local pd = Instance.new("UIPadding"); pd.PaddingLeft = UDim.new(0, 8); pd.PaddingRight = UDim.new(0, 8); pd.Parent = ob end
        autoText(ob, 11, 8)
        ob.MouseEnter:Connect(function() tw(ob, .08, { BackgroundTransparency = 0.35 }) end)
        ob.MouseLeave:Connect(function() tw(ob, .08, { BackgroundTransparency = 1 }) end)
        ob.MouseButton1Click:Connect(function() setSel(k, true); ddClose() end)
    end
    paint()
    Theme.L[#Theme.L + 1] = paint; Theme.AccL[#Theme.AccL + 1] = paint
    btn.MouseButton1Click:Connect(function()
        if Dd.cur == rec then ddClose() else ddOpen(rec) end
    end)
    local obj = { key = key }
    function obj.Get() return sel end
    function obj.Set(i) if opts[i] then setSel(i, false) end end
    Controls[key] = obj
    SearchIndex[#SearchIndex + 1] = { f = c, t = txt:lower(), section = CurrentSection }
    return obj
end

-- ── Selector múltiple de partes del cuerpo ──
local function mkBodySelect(par, onChange)
    FeatureCount = FeatureCount + 1
    local PARTS = {
        { key = "Head",  label = "Cabeza",      rb = "Head" },
        { key = "Torso", label = "Torso",       rb = "HumanoidRootPart" },
        { key = "LAr",   label = "Brazo izq.",  rb = "Left Arm" },
        { key = "RAr",   label = "Brazo der.",  rb = "Right Arm" },
        { key = "LLeg",  label = "Pierna izq.", rb = "Left Leg" },
        { key = "RLeg",  label = "Pierna der.", rb = "Right Leg" },
        { key = "LHand", label = "Mano izq.",   rb = "LeftHand" },
        { key = "RHand", label = "Mano der.",   rb = "RightHand" },
        { key = "LFoot", label = "Pie izq.",    rb = "LeftFoot" },
        { key = "RFoot", label = "Pie der.",    rb = "RightFoot" },
    }
    local sel = {}
    for _, p in ipairs(PARTS) do sel[p.key] = false end
    local ITEM_H, COLS = 34, 2
    local rowsN = math.ceil(#PARTS / COLS)
    local OPEN_H = rowsN * ITEM_H + 50
    local wrap = fr(par, UDim2.new(1, -20, 0, 44), nil, CARD, 0)
    corner(wrap, 10); stk(wrap, STR, 1); hoverFx(wrap, par, 22, 22)
    wrap.ClipsDescendants = true
    local hdr = fr(wrap, UDim2.new(1, 0, 0, 44), nil, WHITE, 1)
    local hLbl = lbl(hdr, "Partes objetivo", 13, TEXT, F.Bold)
    hLbl.Size = UDim2.new(1, -150, 1, 0); hLbl.Position = UDim2.new(0, 14, 0, 0)
    local sumLbl = lbl(hdr, "Ninguna", 11, SUB, F.Reg, Enum.TextXAlignment.Right)
    sumLbl.Size = UDim2.new(0, 110, 1, 0); sumLbl.Position = UDim2.new(1, -140, 0, 0)
    local arrLbl = lbl(hdr, "▾", 14, ACC, F.Bold, Enum.TextXAlignment.Center)
    arrLbl.Size = UDim2.new(0, 22, 1, 0); arrLbl.Position = UDim2.new(1, -28, 0, 0); regAcc(arrLbl, "TextColor3")
    fr(wrap, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 0, 43), STR, 0)
    local panel = fr(wrap, UDim2.new(1, 0, 0, OPEN_H), UDim2.new(0, 0, 0, 44), WHITE, 1)
    local qRow = fr(panel, UDim2.new(1, -16, 0, 26), UDim2.new(0, 8, 0, 8), WHITE, 1)
    local ql = Instance.new("UIListLayout"); ql.FillDirection = Enum.FillDirection.Horizontal
    ql.SortOrder = Enum.SortOrder.LayoutOrder; ql.Padding = UDim.new(0, 5); ql.Parent = qRow
    local checkRefs = {}
    local function summary()
        local count = 0
        for _, v in pairs(sel) do if v then count = count + 1 end end
        if count == 0 then sumLbl.Text = "Ninguna"
        elseif count == #PARTS then sumLbl.Text = "Todas"
        elseif count == 1 then
            for _, p in ipairs(PARTS) do if sel[p.key] then sumLbl.Text = p.label end end
        else sumLbl.Text = count .. " partes" end
    end
    local function collect()
        local out = {}
        for _, p in ipairs(PARTS) do if sel[p.key] then out[#out + 1] = p.rb end end
        return out
    end
    local listeners = {}
    local function changed()
        summary()
        if onChange then onChange(collect()) end
        for _, f in ipairs(listeners) do pcall(f) end
    end
    local function applyPreset(keys)
        for k in pairs(sel) do sel[k] = false end
        for _, k in ipairs(keys) do sel[k] = true end
        for _, ref in pairs(checkRefs) do ref.refresh() end
        changed()
    end
    local presets = {
        { l = "Cabeza",    k = { "Head" } },
        { l = "Cab+Torso", k = { "Head", "Torso" } },
        { l = "Manos",     k = { "LHand", "RHand" } },
        { l = "Pies",      k = { "LFoot", "RFoot" } },
        { l = "Todo",      k = { "Head", "Torso", "LAr", "RAr", "LLeg", "RLeg", "LHand", "RHand", "LFoot", "RFoot" } },
        { l = "Nada",      k = {} },
    }
    for k, pr in ipairs(presets) do
        local qb = Instance.new("TextButton"); qb.Text = pr.l; qb.LayoutOrder = k
        qb.Font = F.Med; qb.TextSize = 10; qb.TextColor3 = SUB
        qb.BackgroundColor3 = STR; qb.BackgroundTransparency = 0.4; qb.Size = UDim2.new(0, 0, 1, 0)
        qb.AutoButtonColor = false; qb.Parent = qRow; corner(qb, 6); qb.AutomaticSize = Enum.AutomaticSize.X
        local p2 = Instance.new("UIPadding"); p2.PaddingLeft = UDim.new(0, 9); p2.PaddingRight = UDim.new(0, 9); p2.Parent = qb
        qb.MouseButton1Click:Connect(function() applyPreset(pr.k) end)
        qb.MouseEnter:Connect(function() tw(qb, .1, { BackgroundColor3 = ACC, BackgroundTransparency = 0, TextColor3 = onAcc() }) end)
        qb.MouseLeave:Connect(function() tw(qb, .1, { BackgroundColor3 = STR, BackgroundTransparency = 0.4, TextColor3 = SUB }) end)
    end
    for k, part in ipairs(PARTS) do
        local col, row2 = (k - 1) % COLS, math.floor((k - 1) / COLS)
        local iW = 1 / COLS
        local item = fr(panel, UDim2.new(iW, -12, 0, ITEM_H - 4),
            UDim2.new(col * iW, col == 0 and 8 or 4, 0, 44 + row2 * ITEM_H), WHITE, 1)
        local box = fr(item, UDim2.new(0, 16, 0, 16), UDim2.new(0, 2, 0.5, -8), STR, 0.4)
        corner(box, 4)
        local bst = stk(box, STR, 1.5)
        local chk = lbl(box, "✓", 11, WHITE, F.Bold, Enum.TextXAlignment.Center)
        chk.Size = UDim2.new(1, 0, 1, 0); chk.TextTransparency = 1; regOn(chk, "TextColor3")
        local pLbl = lbl(item, part.label, 12, TEXT)
        pLbl.Size = UDim2.new(1, -28, 1, 0); pLbl.Position = UDim2.new(0, 26, 0, 0)
        local ov = Instance.new("TextButton"); ov.Text = ""; ov.BackgroundTransparency = 1
        ov.Size = UDim2.new(1, 0, 1, 0); ov.Parent = item
        local function refresh()
            local on = sel[part.key]
            tw(box, .14, { BackgroundColor3 = on and ACC or STR, BackgroundTransparency = on and 0 or 0.4 })
            tw(bst, .14, { Color = on and ACC or STR }); tw(chk, .1, { TextTransparency = on and 0 or 1 })
        end
        checkRefs[part.key] = { refresh = refresh }
        ov.MouseButton1Click:Connect(function()
            sel[part.key] = not sel[part.key]; refresh(); changed()
        end)
        ov.MouseEnter:Connect(function() item.BackgroundTransparency = 0.88 end)
        ov.MouseLeave:Connect(function() item.BackgroundTransparency = 1 end)
    end
    local isOpen = false
    local hBtn = Instance.new("TextButton"); hBtn.Text = ""; hBtn.BackgroundTransparency = 1
    hBtn.Size = UDim2.new(1, 0, 1, 0); hBtn.Parent = hdr
    hBtn.MouseButton1Click:Connect(function()
        isOpen = not isOpen
        tw(arrLbl, .2, { Rotation = isOpen and 180 or 0 })
        tw(wrap, .24, { Size = UDim2.new(1, -20, 0, isOpen and 44 + OPEN_H or 44) }, QUINT)
    end)
    return {
        GetSelected = collect,
        Parts = PARTS,
        IsSelected = function(k) return sel[k] == true end,
        SetPart = function(k, v)
            if sel[k] == nil then return end
            sel[k] = v and true or false
            if checkRefs[k] then checkRefs[k].refresh() end
            changed()
        end,
        SetAll = function(keys) applyPreset(keys) end,
        OnChange = function(f) listeners[#listeners + 1] = f end,
    }
end

-- ══════════════════════════════════════════════════════
-- FONDOS
-- ══════════════════════════════════════════════════════
local function bgUrl(id) return "rbxthumb://type=Asset&id=" .. tostring(id) .. "&w=420&h=420" end
local function pickBg()
    if Store.BgId then
        for _, x in ipairs(CFG.Backgrounds) do
            if x.id ~= "" and x.id == Store.BgId then return x end
        end
    end
    local b = CFG.Backgrounds[CFG.BgIndex]
    if b and b.id ~= "" then return b end
    for _, x in ipairs(CFG.Backgrounds) do if x.id ~= "" then return x end end
    return { name = "-", id = "0" }
end

-- ══════════════════════════════════════════════════════
-- INTRO (usa el tema y el acento guardados)
-- ══════════════════════════════════════════════════════
local function runIntro(onBuild)
    local light = (initTheme == "Blanco")
    local acc = (isLightCol(ACC) and light) and Color3.fromRGB(110, 120, 150) or ACC
    local ah, as, av = acc:ToHSV()
    local acc2 = Color3.fromHSV((ah + 0.07) % 1, math.clamp(as * 0.8, 0, 1), math.clamp(av * 1.06, 0, 1))

    local sg = Instance.new("ScreenGui"); sg.Name = "UI3R_Intro"; sg.ResetOnSpawn = false
    sg.IgnoreGuiInset = true; sg.DisplayOrder = 100
    sg.ZIndexBehavior = Enum.ZIndexBehavior.Sibling; sg.Parent = lp.PlayerGui
    Maid.obj(sg)

    local CY = 0.44
    local function ctr(w, h, oy, col, alp, z)
        local f = fr(sg, UDim2.new(0, w, 0, h), UDim2.new(0.5, 0, CY, oy or 0), col or WHITE, alp or 1)
        f.AnchorPoint = Vector2.new(0.5, 0.5); f.ZIndex = z or 2; return f
    end
    local KP = NumberSequenceKeypoint.new

    local bg = fr(sg, UDim2.new(1, 0, 1, 0), nil, P0.BG, 1); bg.ZIndex = 1
    tw(bg, .4, { BackgroundTransparency = 0 })

    local halo = ctr(560, 560, 0, acc, 0.92, 2); corner(halo, 280)
    local halo2 = ctr(330, 330, 0, acc, 0.88, 2); corner(halo2, 165)

    -- Polvo de luz
    local dust = {}
    for k = 1, 16 do
        local sz = math.random(2, 4)
        local d = fr(sg, UDim2.new(0, sz, 0, sz), UDim2.new(0.5, 0, 0.5, 0), acc, 0.5)
        d.ZIndex = 3; corner(d, sz)
        dust[k] = { f = d, px = math.random(8, 92) / 100, py = math.random(30, 95) / 100,
            sp = math.random(8, 24) / 1000, ph = math.random() * math.pi * 2 }
    end

    -- Anillos (el arco es un UIGradient girando sobre el UIStroke)
    local ringA = ctr(168, 168, 0, WHITE, 1, 4); corner(ringA, 84)
    local sA = stk(ringA, acc, 2.5)
    local gA = Instance.new("UIGradient")
    gA.Transparency = NumberSequence.new({ KP(0, 0), KP(0.4, 0.15), KP(0.55, 1), KP(1, 1) }); gA.Parent = sA
    local ringB = ctr(134, 134, 0, WHITE, 1, 4); corner(ringB, 67)
    local sB = stk(ringB, P0.SUB, 1)
    local gB = Instance.new("UIGradient")
    gB.Transparency = NumberSequence.new({ KP(0, 0.1), KP(0.24, 0.1), KP(0.25, 1), KP(0.49, 1),
        KP(0.5, 0.1), KP(0.74, 0.1), KP(0.75, 1), KP(1, 1) }); gB.Parent = sB
    local orbs = {}
    for k = 1, 3 do
        local o = fr(sg, UDim2.new(0, 7, 0, 7), UDim2.new(0.5, 0, CY, 0), acc, 0)
        o.AnchorPoint = Vector2.new(0.5, 0.5); o.ZIndex = 5; corner(o, 4)
        orbs[k] = { f = o, p = (k - 1) * (math.pi * 2 / 3) }
    end

    -- Logo
    local logo = ctr(64, 64, 0, CFG.LogoColor, 0, 6); corner(logo, 18)
    local lg = Instance.new("UIGradient")
    lg.Color = ColorSequence.new(Color3.fromRGB(62, 66, 100), Color3.fromRGB(28, 30, 50)); lg.Rotation = 135; lg.Parent = logo
    stk(logo, acc, 2)
    local glyph = Instance.new("ImageLabel")
    glyph.Image = ICONS["code"] or ""; glyph.ImageColor3 = WHITE
    glyph.BackgroundTransparency = 1; glyph.ScaleType = Enum.ScaleType.Fit
    glyph.Size = UDim2.new(0, 28, 0, 28); glyph.Position = UDim2.new(0.5, -14, 0.5, -14)
    glyph.Parent = logo
    glyph.Size = UDim2.new(1, 0, 1, 0); glyph.ZIndex = 7
    local logoSc = Instance.new("UIScale"); logoSc.Scale = 0; logoSc.Parent = logo

    -- Título letra a letra
    local WORD, LS = CFG.Title, 34
    local lc = ctr(#WORD * LS + 10, 48, 124, WHITE, 1, 6)
    local slots = {}
    for k = 1, #WORD do
        local sl = fr(lc, UDim2.new(0, LS, 1, 0), UDim2.new(0.5, (k - 1 - #WORD / 2) * LS, 0, 0), WHITE, 1)
        sl.ZIndex = 6
        local l = lbl(sl, WORD:sub(k, k), 36, P0.TEXT, F.Title, Enum.TextXAlignment.Center)
        l.Size = UDim2.new(1, 0, 1, 0); l.TextTransparency = 1; l.ZIndex = 6
        local usc = Instance.new("UIScale"); usc.Scale = 0; usc.Parent = sl
        slots[k] = { lb = l, usc = usc }
    end
    local ul = ctr(0, 2, 156, acc, 0.15, 6); corner(ul, 1)
    local ug = Instance.new("UIGradient")
    ug.Transparency = NumberSequence.new({ KP(0, 1), KP(0.5, 0), KP(1, 1) }); ug.Parent = ul
    local sub = lbl(sg, CFG.Author .. "  ·  v" .. CFG.Version, 12, P0.SUB, F.Reg, Enum.TextXAlignment.Center)
    sub.AnchorPoint = Vector2.new(0.5, 0.5); sub.Size = UDim2.new(0, 360, 0, 20)
    sub.Position = UDim2.new(0.5, 0, CY, 172); sub.TextTransparency = 1; sub.ZIndex = 6; italic(sub)

    -- Barra de progreso + estado
    local pw = fr(sg, UDim2.new(0, 300, 0, 4), UDim2.new(0.5, 0, 1, -64), P0.STR, 0)
    pw.AnchorPoint = Vector2.new(0.5, 0.5); pw.ZIndex = 7; corner(pw, 2)
    local pf = fr(pw, UDim2.new(0, 0, 1, 0), nil, WHITE, 0); pf.ZIndex = 7; corner(pf, 2)
    local pg = Instance.new("UIGradient"); pg.Color = ColorSequence.new(acc, acc2); pg.Parent = pf
    local STAGES = { "Iniciando módulos", "Cargando interfaz", "Aplicando tema", "Sincronizando ajustes", "Listo" }
    local st = lbl(sg, STAGES[1], 11, P0.SUB, F.Med)
    st.Size = UDim2.new(0, 220, 0, 16); st.Position = UDim2.new(0.5, -150, 1, -92); st.ZIndex = 7
    local pct = lbl(sg, "0%", 11, P0.TEXT, F.Mono, Enum.TextXAlignment.Right)
    pct.Size = UDim2.new(0, 80, 0, 16); pct.AnchorPoint = Vector2.new(1, 0)
    pct.Position = UDim2.new(0.5, 150, 1, -92); pct.ZIndex = 7

    local t, prog0, PD = 0, nil, 2.1
    local tickFn = Ticker.add(function(dt)
        t = t + dt
        gA.Rotation = t * 170; gB.Rotation = -t * 60
        halo.BackgroundTransparency = 0.92 + math.sin(t * 2) * 0.025
        halo2.BackgroundTransparency = 0.88 + math.sin(t * 2.6 + 1) * 0.03
        for _, o in ipairs(orbs) do
            local a = t * 1.7 + o.p
            o.f.Position = UDim2.new(0.5, math.cos(a) * 84, CY, math.sin(a) * 84)
        end
        for _, d in ipairs(dust) do
            local ny = d.py - (t * d.sp) % 1
            if ny < -0.05 then ny = ny + 1 end
            d.f.Position = UDim2.new(d.px + math.sin(t * .5 + d.ph) * .012, 0, ny + math.sin(t * .7 + d.ph) * .008, 0)
        end
        if prog0 then
            local p = math.clamp((os.clock() - prog0) / PD, 0, 1)
            local e = p * p * (3 - 2 * p)
            pf.Size = UDim2.new(e, 0, 1, 0)
            pct.Text = math.floor(e * 100 + .5) .. "%"
            st.Text = STAGES[math.min(#STAGES, 1 + math.floor(e * (#STAGES - 0.01)))]
        end
    end)

    task.spawn(function()
        task.wait(.2)
        tw(logoSc, .5, { Scale = 1 }, BACK)
        task.wait(.3)
        tw(ul, .6, { Size = UDim2.new(0, 150, 0, 2) }, QUINT)
        for _, s in ipairs(slots) do
            task.wait(.08)
            tw(s.usc, .22, { Scale = 1.2 }, BACK)
            tw(s.lb, .18, { TextTransparency = 0 }); task.wait(.1); tw(s.usc, .14, { Scale = 1 })
        end
        tw(sub, .5, { TextTransparency = 0 })
        prog0 = os.clock()
        task.wait(PD + 0.2)
        pf.Size = UDim2.new(1, 0, 1, 0); pct.Text = "100%"; st.Text = STAGES[#STAGES]
        local fl = fr(sg, UDim2.new(1, 0, 1, 0), nil, acc, 1); fl.ZIndex = 20
        tw(fl, .08, { BackgroundTransparency = 0.7 }); task.wait(.08); tw(fl, .3, { BackgroundTransparency = 1 })
        -- La UI se construye con la pantalla aún opaca y aparece al desvanecerse la intro
        onBuild()
        tw(logoSc, .45, { Scale = 1.35 }, QUINT)
        for _, d in ipairs(sg:GetDescendants()) do
            if d:IsA("GuiObject") then
                tw(d, .4, { BackgroundTransparency = 1 })
                if d:IsA("TextLabel") then tw(d, .4, { TextTransparency = 1 }) end
            elseif d:IsA("UIStroke") then
                tw(d, .4, { Transparency = 1 })
            end
        end
        task.wait(.6)
        Ticker.remove(tickFn)
        sg:Destroy()
    end)
end

-- ══════════════════════════════════════════════════════
-- BOTONES FLOTANTES (arrastrables, enlazados a sus toggles)
-- ══════════════════════════════════════════════════════
local FloatButtons = {}
local FloatOn = false
local FloatSel = {}   -- { ESP=true, AutoShoot=false, ... } (guardado en Flags.floatSel)
do
    local sv = type(Flags.floatSel) == "table" and Flags.floatSel or nil
    for _, n in ipairs({ "ESP", "AutoShoot", "SilentAim", "Invisible" }) do
        if sv then FloatSel[n] = (sv[n] == true) else FloatSel[n] = true end
    end
end
local function refreshFloat()
    for name, fb in pairs(FloatButtons) do
        fb.btn.Visible = FloatOn and FloatSel[name] == true
    end
end

local function buildFloatButtons(gui)
    local BTN = 54
    local defs = {
        { name = "ESP",       label = "ESP",    icon = "eye",       col = Color3.fromRGB(60, 190, 120),  link = "esp:ESP activo" },
        { name = "AutoShoot", label = "Auto",   icon = "crosshair", col = Color3.fromRGB(90, 120, 255),  link = "combat:Auto Shoot (Normal)" },
        { name = "SilentAim", label = "Silent", icon = "target",    col = Color3.fromRGB(170, 90, 255),  link = "combat:Silent Aim" },
        { name = "Invisible", label = "Invis",  icon = "eye-off",   col = Color3.fromRGB(230, 80, 80),   link = "visual:Invisible" },
    }
    for k, def in ipairs(defs) do
        local btn = Instance.new("TextButton"); btn.Text = ""
        btn.BackgroundColor3 = BG; btn.BackgroundTransparency = 0.08
        btn.Size = UDim2.new(0, BTN, 0, BTN)
        btn.Position = UDim2.new(1, -BTN - 16, 0, 180 + (k - 1) * (BTN + 8))
        btn.AutoButtonColor = false; btn.Parent = gui; btn.Visible = false
        corner(btn, 15)
        local bs = stk(btn, STR, 1.5)
        local ic = Instance.new("ImageLabel")
        ic.Image = ICONS[def.icon] or ""
        ic.ImageColor3 = SUB
        ic.BackgroundTransparency = 1
        ic.ScaleType = Enum.ScaleType.Fit
        ic.Size = UDim2.new(0, 24, 0, 24); ic.Position = UDim2.new(0.5, -12, 0, 7)
        ic.Parent = btn
        local nm = lbl(btn, def.label, 9, SUB, F.Bold, Enum.TextXAlignment.Center)
        nm.Size = UDim2.new(1, 0, 0, 14); nm.Position = UDim2.new(0, 0, 1, -19)
        press(btn)
        local dragSt = makeDrag(btn, btn, { inside = true, threshold = 6 })
        local fb = { btn = btn, state = false, color = def.col }
        function fb.SetState(on)
            fb.state = on and true or false
            local o = fb.state
            tw(btn, .18, { BackgroundColor3 = o and def.col or BG })
            tw(ic, .18, { ImageColor3 = o and WHITE or SUB }); tw(nm, .18, { TextColor3 = o and WHITE or SUB })
            tw(bs, .18, { Color = o and def.col or STR })
        end
        function fb.SetVisible(v) btn.Visible = v end
        btn.MouseButton1Click:Connect(function()
            if dragSt.moved then return end
            local ctl = Controls[def.link]
            if ctl then ctl.Set(not ctl.Get()) else fb.SetState(not fb.state) end
        end)
        btn.MouseEnter:Connect(function() tw(btn, .1, { BackgroundTransparency = 0 }) end)
        btn.MouseLeave:Connect(function() tw(btn, .1, { BackgroundTransparency = 0.08 }) end)
        bindFlag(def.link, function(v) fb.SetState(v) end)
        if Flags[def.link] == true then fb.SetState(true) end
        FloatButtons[def.name] = fb
    end
    refreshFloat()
end

-- ══════════════════════════════════════════════════════
-- VENTANA PRINCIPAL
-- ══════════════════════════════════════════════════════
local function buildUI()
    local gui = Instance.new("ScreenGui"); gui.Name = "UI3R"; gui.ResetOnSpawn = false
    gui.ZIndexBehavior = Enum.ZIndexBehavior.Sibling; gui.DisplayOrder = 10; gui.Parent = lp.PlayerGui
    Maid.obj(gui); UI.Gui = gui
    Theme.Roots[#Theme.Roots + 1] = gui

    local usc = Instance.new("UIScale"); usc.Parent = gui
    local function updSc()
        local vp = gui.AbsoluteSize
        usc.Scale = math.clamp(vp.X / 1280, .65, 1.5) * UI.UserScale
        UI.Scale = usc.Scale
    end
    UI.UpdScale = updSc; updSc()
    gui:GetPropertyChangedSignal("AbsoluteSize"):Connect(updSc)

    -- ── Toast ──
    -- kind: "success" (check, verde) | "warning" (alert, ámbar) | "error" (ban, rojo) | nil/"info" (acento)
    local TOAST_KINDS = {
        success = { icon = "check", col = Color3.fromRGB(70, 200, 120) },
        warning = { icon = "alert", col = Color3.fromRGB(235, 175, 60) },
        error   = { icon = "ban",   col = Color3.fromRGB(230, 80, 80)  },
    }
    local toast = fr(gui, UDim2.new(0, 120, 0, 36), UDim2.new(0.5, 0, 1, -70), CARD, 1)
    toast.AnchorPoint = Vector2.new(0.5, 1); toast.ZIndex = 60; corner(toast, 10)
    local tst = stk(toast, ACC, 1.2); tst.Transparency = 1
    local tIc = Instance.new("ImageLabel")
    tIc.BackgroundTransparency = 1; tIc.ScaleType = Enum.ScaleType.Fit
    tIc.Size = UDim2.new(0, 14, 0, 14); tIc.ImageTransparency = 1
    tIc.ZIndex = 61; tIc.Parent = toast
    local tl = lbl(toast, "", 12, TEXT, F.Med, Enum.TextXAlignment.Center)
    tl.Size = UDim2.new(1, 0, 1, 0); tl.TextTransparency = 1; tl.ZIndex = 61
    local ntoken = 0
    UI.NotifyImpl = function(txt, kind)
        ntoken = ntoken + 1; local my = ntoken
        local k = TOAST_KINDS[kind]
        local col = k and k.col or ACC
        local iconKey = k and k.icon or "info"
        tl.Text = txt; tst.Color = col
        tIc.Image = ICONS[iconKey] or ""; tIc.ImageColor3 = col
        local pad = 40
        local txtW = textW(txt, 12, F.Med)
        toast.Size = UDim2.new(0, txtW + pad + 20, 0, 36)
        -- posiciona ícono a la izquierda, texto desplazado y centrado respecto al resto
        tIc.Position = UDim2.new(0, 14, 0.5, -7)
        tl.Size = UDim2.new(1, -34, 1, 0); tl.Position = UDim2.new(0, 24, 0, 0)
        toast.Position = UDim2.new(0.5, 0, 1, -62)
        toast.BackgroundTransparency = 1; tl.TextTransparency = 1; tIc.ImageTransparency = 1
        tw(toast, .28, { Position = UDim2.new(0.5, 0, 1, -78), BackgroundTransparency = 0 }, QUINT)
        tw(tl, .25, { TextTransparency = 0 }); tw(tst, .25, { Transparency = 0 }); tw(tIc, .25, { ImageTransparency = 0 })
        task.delay(2.3, function()
            if my ~= ntoken then return end
            tw(toast, .3, { Position = UDim2.new(0.5, 0, 1, -62), BackgroundTransparency = 1 })
            tw(tl, .25, { TextTransparency = 1 }); tw(tst, .25, { Transparency = 1 }); tw(tIc, .25, { ImageTransparency = 1 })
        end)
    end

    -- ── Pastilla (ventana cerrada) ──
    local pill = Instance.new("TextButton")
    pill.Text = CFG.Title; pill.Font = F.Bold; pill.TextSize = 12
    pill.TextColor3 = TEXT; pill.BackgroundColor3 = BG
    pill.Size = UDim2.new(0, 110, 0, 30); pill.Position = UDim2.new(0.5, 0, 1, -35)
    pill.AnchorPoint = Vector2.new(0.5, 0.5); pill.AutoButtonColor = false
    pill.TextXAlignment = Enum.TextXAlignment.Center
    pill.Visible = false; pill.Parent = gui; corner(pill, 15); stk(pill, STR, 1.5)
    local pillIc = Instance.new("ImageLabel")
    pillIc.Image = ICONS["code"] or ""; pillIc.ImageColor3 = ACC
    pillIc.BackgroundTransparency = 1; pillIc.ScaleType = Enum.ScaleType.Fit
    pillIc.Size = UDim2.new(0, 13, 0, 13); pillIc.Position = UDim2.new(0, 12, 0.5, -6.5)
    pillIc.Parent = pill; regAcc(pillIc, "ImageColor3")
    local pillTextPad = Instance.new("UIPadding")
    pillTextPad.PaddingLeft = UDim.new(0, 18); pillTextPad.Parent = pill
    local pillDrag = makeDrag(pill, pill, { inside = true, threshold = 5 })

    -- ── Ventana ──
    local win = fr(gui, UDim2.new(0, CFG.W, 0, CFG.H), UDim2.new(0.5, -CFG.W / 2, 0.5, -CFG.H / 2), BG, 0)
    win.ClipsDescendants = true   -- al minimizar no queda ningún resto del panel
    corner(win, 14); stk(win, STR, 1.5)

    local bgImg = Instance.new("ImageLabel")
    bgImg.Image = bgUrl(pickBg().id); bgImg.ImageTransparency = CFG.BgAlpha
    bgImg.BackgroundTransparency = 1; bgImg.ScaleType = Enum.ScaleType.Crop
    bgImg.Size = UDim2.new(1, 0, 0, CFG.H); bgImg.ZIndex = 0; bgImg.Parent = win

    local topGlass = fr(win, UDim2.new(1, 0, 0, 96), nil, PANEL, .15); topGlass.ZIndex = 1

    -- ── Barra superior ──
    local BAR_H = 46
    local topBar = fr(win, UDim2.new(1, 0, 0, BAR_H), nil, WHITE, 1); topBar.ZIndex = 3
    local strip = fr(topBar, UDim2.new(1, 0, 0, 3), nil, WHITE, 0)
    local sg2 = Instance.new("UIGradient"); sg2.Parent = strip; regGrad(sg2)
    local logo = fr(topBar, UDim2.new(0, 30, 0, 30), UDim2.new(0, 12, 0.5, -14), CFG.LogoColor, 0)
    corner(logo, 9)
    local logoGrad = Instance.new("UIGradient")
    logoGrad.Color = ColorSequence.new(Color3.fromRGB(62, 66, 100), Color3.fromRGB(28, 30, 50))
    logoGrad.Rotation = 135; logoGrad.Parent = logo
    local logoL = Instance.new("ImageLabel")
    logoL.Image = ICONS["code"] or ""; logoL.ImageColor3 = WHITE
    logoL.BackgroundTransparency = 1; logoL.ScaleType = Enum.ScaleType.Fit
    logoL.Size = UDim2.new(0, 16, 0, 16); logoL.Position = UDim2.new(0.5, -8, 0.5, -8)
    logoL.Parent = logo
    -- logo giratorio + aro de acento
    local logoRing = stk(logo, ACC, 1.6); regAcc(logoRing, "Color")
    local logoRingGrad = Instance.new("UIGradient")
    logoRingGrad.Transparency = NumberSequence.new({
        NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(0.45, 0.2),
        NumberSequenceKeypoint.new(0.55, 1), NumberSequenceKeypoint.new(1, 1) })
    logoRingGrad.Parent = logoRing
    Ticker.add(function(dt)
        if UI.Open and not Motion.off then
            logoL.Rotation = (logoL.Rotation + dt * 120) % 360
            logoRingGrad.Rotation = (logoRingGrad.Rotation + dt * 220) % 360
        end
        if pill.Visible and not Motion.off then pillIc.Rotation = (pillIc.Rotation + dt * 120) % 360 end
    end)
    local titL = lbl(topBar, CFG.Title, 16, TEXT, F.Title)
    titL.Size = UDim2.new(0, 80, 0, 22); titL.Position = UDim2.new(0, 52, 0, 5)
    local authL = lbl(topBar, CFG.Author, 10, SUB, F.Med)
    authL.Size = UDim2.new(0, 140, 0, 14); authL.Position = UDim2.new(0, 52, 0, 26); italic(authL)

    makeDrag(win, topBar)

    local function mkWinBtn(sym, xOff, hCol, fn)
        local b = Instance.new("TextButton"); b.Text = sym
        b.Font = F.Bold; b.TextSize = 13; b.TextColor3 = SUB
        b.BackgroundColor3 = PANEL; b.BackgroundTransparency = 0.3
        b.Size = UDim2.new(0, 26, 0, 22); b.Position = UDim2.new(1, xOff, 0.5, -11)
        b.AutoButtonColor = false; b.Parent = topBar; corner(b, 7); stk(b, STR, 1)
        b.MouseEnter:Connect(function() tw(b, .1, { BackgroundColor3 = hCol, BackgroundTransparency = 0, TextColor3 = WHITE }) end)
        b.MouseLeave:Connect(function() tw(b, .1, { BackgroundColor3 = PANEL, BackgroundTransparency = 0.3, TextColor3 = SUB }) end)
        b.MouseButton1Click:Connect(fn); return b
    end

    -- ── Abrir / cerrar / minimizar ──
    local winVisible, winBusy = true, false
    local winScale = Instance.new("UIScale"); winScale.Parent = win
    local pillScale = Instance.new("UIScale"); pillScale.Parent = pill
    local savedPos = win.Position
    local PW, PH = 110, 30
    local S_MIN = 0.06
    local function posAtPill(sc, w, h)
        return UDim2.new(pill.Position.X.Scale, pill.Position.X.Offset - sc * w / 2,
                         pill.Position.Y.Scale, pill.Position.Y.Offset - sc * h / 2)
    end
    local function closeWin(fromX)
        if winBusy or not winVisible then return end
        winBusy = true; winVisible = false; UI.Open = false; ddClose()
        savedPos = win.Position
        local w, h = win.Size.X.Offset, win.Size.Y.Offset
        if fromX then
            pill.Position = UDim2.new(win.Position.X.Scale, win.Position.X.Offset + PW / 2,
                win.Position.Y.Scale, win.Position.Y.Offset + math.min(h, CFG.H) / 2)
        end
        local info = TweenInfo.new(.32, BACK, Enum.EasingDirection.In)
        TweenService:Create(winScale, info, { Scale = S_MIN }):Play()
        TweenService:Create(win, info, { Position = posAtPill(S_MIN, w, h) }):Play()
        task.wait(.28)
        pill.BackgroundTransparency = 1; pill.TextTransparency = 1; pillScale.Scale = .5; pill.Visible = true
        tw(pill, .22, { BackgroundTransparency = 0, TextTransparency = 0 })
        tw(pillScale, .32, { Scale = 1 }, BACK)
        task.wait(.04)
        win.Visible = false; win.Position = savedPos; winScale.Scale = 1
        winBusy = false
    end
    local function openWin()
        if winBusy or winVisible then return end
        winBusy = true; winVisible = true; UI.Open = true
        local w, h = win.Size.X.Offset, win.Size.Y.Offset
        win.Position = posAtPill(S_MIN, w, h); winScale.Scale = S_MIN; win.Visible = true
        tw(pill, .15, { BackgroundTransparency = 1, TextTransparency = 1 }); tw(pillScale, .15, { Scale = .5 })
        local info = TweenInfo.new(.38, BACK, Enum.EasingDirection.Out)
        TweenService:Create(winScale, info, { Scale = 1 }):Play()
        TweenService:Create(win, info, { Position = savedPos }):Play()
        task.wait(.15)
        pill.Visible = false; pill.TextTransparency = 0; pillScale.Scale = 1
        task.wait(.23)
        winBusy = false
    end
    UI.Toggle = function() if winVisible then closeWin(false) else openWin() end end
    pill.MouseButton1Click:Connect(function()
        if pillDrag.moved then return end   -- arrastrar la pastilla no abre la ventana
        openWin()
    end)

    mkWinBtn("×", -38, Color3.fromRGB(220, 70, 70), function() closeWin(true) end)
    local minimized = false
    mkWinBtn("−", -68, Color3.fromRGB(200, 150, 30), function()
        minimized = not minimized; UI.Collapsed = minimized; ddClose()
        tw(win, .3, { Size = UDim2.new(0, CFG.W, 0, minimized and BAR_H or CFG.H) }, QUINT)
    end)
    local function themeIcon()
        if Theme.Name == "Blanco" then return "☀"
        elseif Theme.Name == "Negro" then return "☾"
        else return "✦" end
    end
    function Theme.toggle()
        if Theme.Name == "Blanco" then Theme.set("Negro")
        elseif Theme.Name == "Negro" then Theme.set("LiquidGlass")
        else Theme.set("Blanco") end
    end
    local themeBtn = mkWinBtn(themeIcon(), -98, Color3.fromRGB(90, 100, 140), function() Theme.toggle() end)
    Theme.L[#Theme.L + 1] = function() themeBtn.Text = themeIcon() end

    -- ── Botón de búsqueda (ícono, no texto) ──
    local SearchOpen = false
    local toggleSearch -- se asigna después de construir el overlay
    local searchBtn = Instance.new("TextButton"); searchBtn.Text = ""
    searchBtn.BackgroundColor3 = PANEL; searchBtn.BackgroundTransparency = 0.3
    searchBtn.Size = UDim2.new(0, 26, 0, 22); searchBtn.Position = UDim2.new(1, -128, 0.5, -11)
    searchBtn.AutoButtonColor = false; searchBtn.Parent = topBar; corner(searchBtn, 7); stk(searchBtn, STR, 1)
    local searchBtnIc = Instance.new("ImageLabel")
    searchBtnIc.Image = ICONS["search"] or ""; searchBtnIc.ImageColor3 = SUB
    searchBtnIc.BackgroundTransparency = 1; searchBtnIc.ScaleType = Enum.ScaleType.Fit
    searchBtnIc.Size = UDim2.new(0, 13, 0, 13); searchBtnIc.Position = UDim2.new(0.5, -6.5, 0.5, -6.5)
    searchBtnIc.Parent = searchBtn
    searchBtn.MouseEnter:Connect(function()
        if not SearchOpen then
            tw(searchBtn, .1, { BackgroundColor3 = Color3.fromRGB(90, 100, 140), BackgroundTransparency = 0 })
            tw(searchBtnIc, .1, { ImageColor3 = WHITE })
        end
    end)
    searchBtn.MouseLeave:Connect(function()
        if not SearchOpen then
            tw(searchBtn, .1, { BackgroundColor3 = PANEL, BackgroundTransparency = 0.3 })
            tw(searchBtnIc, .1, { ImageColor3 = SUB })
        end
    end)
    searchBtn.MouseButton1Click:Connect(function() if toggleSearch then toggleSearch() end end)

    local sep1 = fr(win, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, 46), STR, 0); sep1.ZIndex = 3
    local sep2 = fr(win, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, 95), STR, 0); sep2.ZIndex = 3

    -- ── Barra de pestañas con scroll ──
    local TAB_W = 86
    local totalTabsW = #CFG.Tabs * TAB_W
    local maxScroll = math.max(0, totalTabsW - CFG.W)
    local tabOuter = fr(win, UDim2.new(1, 0, 0, 48), UDim2.new(0, 0, 0, 47), WHITE, 1)
    tabOuter.ZIndex = 3; tabOuter.ClipsDescendants = true
    local tabInner = fr(tabOuter, UDim2.new(0, totalTabsW, 1, 0), nil, WHITE, 1); tabInner.ZIndex = 3

    local tabHi = fr(tabInner, UDim2.new(0, TAB_W - 10, 0, 38), UDim2.new(0, 5, 0, 5), ACC, 0.86)
    corner(tabHi, 10); regAcc(tabHi, "BackgroundColor3"); tabHi.ZIndex = 3
    local indicator = fr(tabInner, UDim2.new(0, TAB_W - 30, 0, 3), UDim2.new(0, 15, 1, -3), WHITE, 0)
    corner(indicator, 2); indicator.ZIndex = 4
    local ig = Instance.new("UIGradient"); ig.Parent = indicator; regGrad(ig)

    local tabScrollX = 0
    local arrL, arrR
    local function updateArrows()
        if arrL then arrL.Visible = tabScrollX > 2 end
        if arrR then arrR.Visible = tabScrollX < maxScroll - 2 end
    end
    local function scrollTo(x)
        tabScrollX = math.clamp(x, 0, maxScroll)
        tw(tabInner, .28, { Position = UDim2.new(0, -tabScrollX, 0, 0) }, QUINT)
        updateArrows()
    end
    tabOuter.InputChanged:Connect(function(i)
        if i.UserInputType == Enum.UserInputType.MouseWheel then scrollTo(tabScrollX - i.Position.Z * 70) end
    end)
    local function arrowBtn(sym, side)
        local ab = Instance.new("TextButton"); ab.Text = sym
        ab.Font = F.Bold; ab.TextSize = 14; ab.TextColor3 = TEXT
        ab.BackgroundColor3 = BG; ab.BackgroundTransparency = 0.1
        ab.Size = UDim2.new(0, 22, 0, 38); ab.AnchorPoint = Vector2.new(side, 0.5)
        ab.Position = UDim2.new(side, side == 1 and -2 or 2, 0.5, 0)
        ab.AutoButtonColor = false; ab.ZIndex = 6; ab.Parent = tabOuter; corner(ab, 8)
        ab.MouseButton1Click:Connect(function() scrollTo(tabScrollX + (side == 1 and TAB_W * 2 or -TAB_W * 2)) end)
        return ab
    end
    arrL = arrowBtn("‹", 0); arrR = arrowBtn("›", 1); updateArrows()

    -- ── Contenido ──
    local contentArea = fr(win, UDim2.new(1, 0, 0, CFG.H - 96), UDim2.new(0, 0, 0, 96), WHITE, 1)
    contentArea.ClipsDescendants = true; contentArea.ZIndex = 2
    UI.Content = contentArea

    local Pages = {}
    for _, tab in ipairs(CFG.Tabs) do
        local sf = Instance.new("ScrollingFrame"); sf.Name = tab.id
        sf.Size = UDim2.new(1, 0, 1, 0); sf.CanvasSize = UDim2.new(0, 0, 0, 0)
        sf.AutomaticCanvasSize = Enum.AutomaticSize.Y; sf.ScrollBarThickness = 3
        sf.ScrollBarImageColor3 = ACC; regAcc(sf, "ScrollBarImageColor3")
        sf.BackgroundTransparency = 1; sf.BorderSizePixel = 0
        sf.Visible = false; sf.Parent = contentArea
        local ul = Instance.new("UIListLayout")
        ul.SortOrder = Enum.SortOrder.LayoutOrder; ul.Padding = UDim.new(0, 6)
        ul.FillDirection = Enum.FillDirection.Horizontal; ul.Wraps = true   -- recuadros en 2 columnas; el abierto ocupa la fila completa
        ul.HorizontalAlignment = Enum.HorizontalAlignment.Left; ul.VerticalAlignment = Enum.VerticalAlignment.Top; ul.Parent = sf
        local pd = Instance.new("UIPadding")
        pd.PaddingTop = UDim.new(0, 10); pd.PaddingBottom = UDim.new(0, 14)
        pd.PaddingLeft = UDim.new(0, 10); pd.PaddingRight = UDim.new(0, 10); pd.Parent = sf
        Pages[tab.id] = sf
    end

    -- ── Barra de búsqueda (overlay flotante sobre el contenido) ──
    local searchBar = fr(contentArea, UDim2.new(1, -20, 0, 36), UDim2.new(0, 10, 0, 8), CARD, 0)
    searchBar.ClipsDescendants = true; searchBar.ZIndex = 10; searchBar.Visible = false
    corner(searchBar, 10); local searchBarStk = stk(searchBar, ACC, 1.2); regAcc(searchBarStk, "Color")
    local searchIc = Instance.new("ImageLabel")
    searchIc.Image = ICONS["search"] or ""; searchIc.ImageColor3 = SUB
    searchIc.BackgroundTransparency = 1; searchIc.ScaleType = Enum.ScaleType.Fit
    searchIc.Size = UDim2.new(0, 14, 0, 14); searchIc.Position = UDim2.new(0, 12, 0.5, -7)
    searchIc.ZIndex = 11; searchIc.Parent = searchBar
    local searchBox = Instance.new("TextBox")
    searchBox.PlaceholderText = "Buscar función..."; searchBox.Text = ""
    searchBox.Font = F.Med; searchBox.TextSize = 12; searchBox.TextColor3 = TEXT
    searchBox.PlaceholderColor3 = SUB; searchBox.ClearTextOnFocus = false
    searchBox.BackgroundTransparency = 1; searchBox.TextXAlignment = Enum.TextXAlignment.Left
    searchBox.Size = UDim2.new(1, -66, 1, 0); searchBox.Position = UDim2.new(0, 34, 0, 0)
    searchBox.ZIndex = 11; searchBox.Parent = searchBar
    local searchClear = Instance.new("TextButton"); searchClear.Text = ""
    searchClear.BackgroundTransparency = 1; searchClear.Size = UDim2.new(0, 28, 0, 28)
    searchClear.Position = UDim2.new(1, -32, 0.5, -14); searchClear.ZIndex = 11; searchClear.Parent = searchBar
    local searchClearIc = Instance.new("ImageLabel")
    searchClearIc.Image = ICONS["x"] or ""; searchClearIc.ImageColor3 = SUB
    searchClearIc.BackgroundTransparency = 1; searchClearIc.ScaleType = Enum.ScaleType.Fit
    searchClearIc.Size = UDim2.new(0, 11, 0, 11); searchClearIc.Position = UDim2.new(0.5, -5.5, 0.5, -5.5)
    searchClearIc.ZIndex = 12; searchClearIc.Parent = searchClear

    Theme.AccL[#Theme.AccL + 1] = function() searchBtnIc.ImageColor3 = SearchOpen and onAcc() or SUB end
    Theme.L[#Theme.L + 1] = function()
        searchBar.BackgroundColor3 = CARD
        searchIc.ImageColor3 = SUB; searchClearIc.ImageColor3 = SUB
        searchBox.TextColor3 = TEXT; searchBox.PlaceholderColor3 = SUB
        if not SearchOpen then searchBtn.BackgroundColor3 = PANEL; searchBtnIc.ImageColor3 = SUB end
    end

    local tabBtns = {}
    for k, tab in ipairs(CFG.Tabs) do
        local b = Instance.new("TextButton"); b.Text = ""
        b.BackgroundTransparency = 1; b.Size = UDim2.new(0, TAB_W, 1, 0)
        b.Position = UDim2.new(0, (k - 1) * TAB_W, 0, 0); b.AutoButtonColor = false
        b.ZIndex = 5; b.Parent = tabInner

        -- ── icono como ImageLabel con asset ID ──
        local assetId = ICONS[tab.icon] or ""
        local ic = Instance.new("ImageLabel")
        ic.Image = assetId
        ic.ImageColor3 = SUB
        ic.BackgroundTransparency = 1
        ic.ScaleType = Enum.ScaleType.Fit
        ic.Size = UDim2.new(0, 20, 0, 20)
        ic.Position = UDim2.new(0.5, -10, 0, 7)
        ic.ZIndex = 5; ic.Parent = b

        local nm = lbl(b, tab.label, 10, SUB, F.Med, Enum.TextXAlignment.Center)
        nm.Size = UDim2.new(1, 0, 0, 14); nm.Position = UDim2.new(0, 0, 0, 29); nm.ZIndex = 5
        tabBtns[k] = { btn = b, ic = ic, nm = nm, id = tab.id, x = (k - 1) * TAB_W }
    end

    -- Aparición escalonada de los controles al cambiar de pestaña
    local fadeActive = {}
    local function snapFade(root)
        local list = {}
        local function add(o, prop) list[#list + 1] = { o, prop, o[prop] } end
        local function visit(o)
            if o:GetAttribute("NoFade") then return end
            if o.Parent and o.Parent:GetAttribute("NoFade") then return end
            if o:IsA("GuiObject") then
                add(o, "BackgroundTransparency")
                if o:IsA("TextLabel") or o:IsA("TextButton") or o:IsA("TextBox") then add(o, "TextTransparency") end
                if o:IsA("ImageLabel") or o:IsA("ImageButton") then add(o, "ImageTransparency") end
            elseif o:IsA("UIStroke") then
                add(o, "Transparency")
            end
        end
        visit(root)
        for _, d in ipairs(root:GetDescendants()) do visit(d) end
        return list
    end
    local function endFade(page)
        local fa = fadeActive[page]; if not fa then return end
        fadeActive[page] = nil; fa.alive = false
        for _, t in ipairs(fa.tweens) do t:Cancel() end
        for _, e in ipairs(fa.list) do if e[1].Parent then e[1][e[2]] = e[3] end end
    end
    local function staggerPage(page)
        endFade(page)
        local fa = { list = {}, tweens = {}, alive = true }; fadeActive[page] = fa
        local groups = {}
        for _, ch in ipairs(page:GetChildren()) do
            if ch:IsA("GuiObject") then
                local lst = snapFade(ch); groups[#groups + 1] = lst
                for _, e in ipairs(lst) do fa.list[#fa.list + 1] = e end
            end
        end
        for _, e in ipairs(fa.list) do e[1][e[2]] = 1 end
        local info = TweenInfo.new(.32, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
        for k, lst in ipairs(groups) do
            task.delay(math.min(k - 1, 14) * 0.045, function()
                if not fa.alive then return end
                for _, e in ipairs(lst) do
                    if e[3] ~= 1 and e[1].Parent then
                        local t = TweenService:Create(e[1], info, { [e[2]] = e[3] })
                        fa.tweens[#fa.tweens + 1] = t; t:Play()
                    end
                end
            end)
        end
        task.delay(math.min(#groups, 15) * 0.045 + 0.45, function()
            if fadeActive[page] == fa then fadeActive[page] = nil end
        end)
    end

    local curTab = nil
    local function ensureVisible(x)
        local left, right = x, x + TAB_W
        if left < tabScrollX + 26 then scrollTo(left - 26)
        elseif right > tabScrollX + CFG.W - 26 then scrollTo(right - CFG.W + 26) end
    end
    local function selTab(id)
        ddClose()
        if curTab then endFade(Pages[curTab]); Pages[curTab].Visible = false end
        curTab = id; Pages[id].Visible = true
        staggerPage(Pages[id])
        for _, tb in ipairs(tabBtns) do
            local on = (tb.id == id)
            tw(tb.ic, .18, { ImageColor3 = on and accTextCol() or SUB })
            tw(tb.nm, .18, { TextColor3  = on and accTextCol() or SUB })
            if on then
                tw(tabHi, .34, { Position = UDim2.new(0, tb.x + 5, 0, 5) }, QUINT)
                tw(indicator, .34, { Position = UDim2.new(0, tb.x + 15, 1, -3) }, QUINT)
                ensureVisible(tb.x)
            end
        end
    end
    local function refreshTabColors()
        for _, tb in ipairs(tabBtns) do
            local on = (tb.id == curTab)
            tb.ic.ImageColor3 = on and accTextCol() or SUB
            tb.nm.TextColor3  = on and accTextCol() or SUB
        end
    end
    Theme.AccL[#Theme.AccL + 1] = refreshTabColors; Theme.L[#Theme.L + 1] = refreshTabColors

    -- ── Búsqueda global (todas las pestañas) ──
    local tabInfo = {}
    for _, t in ipairs(CFG.Tabs) do tabInfo[t.id] = t end

    local resPage = Instance.new("ScrollingFrame"); resPage.Name = "search_results"
    resPage.Size = UDim2.new(1, 0, 1, -52); resPage.Position = UDim2.new(0, 0, 0, 52)
    resPage.CanvasSize = UDim2.new(0, 0, 0, 0); resPage.AutomaticCanvasSize = Enum.AutomaticSize.Y
    resPage.ScrollBarThickness = 3; resPage.ScrollBarImageColor3 = ACC; regAcc(resPage, "ScrollBarImageColor3")
    resPage.BackgroundTransparency = 1; resPage.BorderSizePixel = 0
    resPage.Visible = false; resPage.ZIndex = 2; resPage.Parent = contentArea
    local resList = Instance.new("UIListLayout")
    resList.SortOrder = Enum.SortOrder.LayoutOrder; resList.Padding = UDim.new(0, 6)
    resList.HorizontalAlignment = Enum.HorizontalAlignment.Center; resList.Parent = resPage
    local resPad = Instance.new("UIPadding")
    resPad.PaddingTop = UDim.new(0, 4); resPad.PaddingBottom = UDim.new(0, 14); resPad.Parent = resPage

    local resRows, resFirst = {}, nil
    local setSearch

    local function pageOfFrame(inst)
        local x = inst
        while x and x.Parent do
            if Pages[x.Name] == x then return x end
            x = x.Parent
        end
    end

    local function jumpTo(target)
        local pg = pageOfFrame(target)
        if not pg then return end
        setSearch(false)
        selTab(pg.Name)
        local expanded = false
        local a = target.Parent
        while a and a ~= pg do
            local gr = Groups[a]
            if gr and not gr.isOpen() then gr.set(true); expanded = true end
            a = a.Parent
        end
        task.delay(expanded and 0.5 or 0.15, function()
            if not (target.Parent and pg.Visible) then return end
            local dy = target.AbsolutePosition.Y - pg.AbsolutePosition.Y
            pg.CanvasPosition = Vector2.new(0, math.max(0, pg.CanvasPosition.Y + dy / UI.Scale - 8))
        end)
        task.delay(1.05, function()
            local st = target:FindFirstChildOfClass("UIStroke")
            if not (st and st.Parent) then return end
            local c0, t0 = st.Color, st.Thickness
            tw(st, .15, { Color = ACC, Thickness = 2.5 })
            task.delay(.9, function()
                if st.Parent then tw(st, .3, { Color = c0, Thickness = t0 }) end
            end)
        end)
    end

    local function clearRes()
        for _, r in ipairs(resRows) do r:Destroy() end
        resRows, resFirst = {}, nil
    end

    local function showResults(q)
        clearRes()
        local n = 0
        for _, e in ipairs(SearchIndex) do
            local target = e.f
            local pg = pageOfFrame(target)
            local tab = pg and tabInfo[pg.Name]
            if tab and (string.find(e.t, q, 1, true) or string.find(string.lower(tab.label), q, 1, true)) then
                n = n + 1
                local nameL = target:FindFirstChildOfClass("TextLabel")
                local row = fr(resPage, UDim2.new(1, -20, 0, 40), nil, CARD, 0.2)
                row.LayoutOrder = n; corner(row, 10)
                local rs = stk(row, STR, 1)
                resRows[#resRows + 1] = row
                if n == 1 then resFirst = target end
                local rIc = Instance.new("ImageLabel")
                rIc.Image = ICONS[tab.icon] or ""; rIc.ImageColor3 = ACC
                rIc.BackgroundTransparency = 1; rIc.ScaleType = Enum.ScaleType.Fit
                rIc.Size = UDim2.new(0, 16, 0, 16); rIc.Position = UDim2.new(0, 14, 0.5, -8)
                rIc.Parent = row
                local rName = lbl(row, nameL and nameL.Text or e.t, 13, TEXT, F.Med)
                rName.Size = UDim2.new(1, -150, 1, 0); rName.Position = UDim2.new(0, 40, 0, 0)
                rName.TextTruncate = Enum.TextTruncate.AtEnd
                local rTab = lbl(row, tab.label, 10, SUB, F.Bold, Enum.TextXAlignment.Right)
                rTab.Size = UDim2.new(0, 90, 1, 0); rTab.Position = UDim2.new(1, -102, 0, 0)
                local ov = Instance.new("TextButton"); ov.Text = ""; ov.BackgroundTransparency = 1
                ov.Size = UDim2.new(1, 0, 1, 0); ov.Parent = row
                ov.MouseEnter:Connect(function() tw(rs, .1, { Color = ACC }) end)
                ov.MouseLeave:Connect(function() tw(rs, .1, { Color = STR }) end)
                ov.MouseButton1Click:Connect(function() jumpTo(target) end)
            end
        end
        if n == 0 then
            local none = lbl(resPage, "Sin resultados para \"" .. q .. "\"", 12, SUB, F.Med, Enum.TextXAlignment.Center)
            none.Size = UDim2.new(1, -20, 0, 40); none.LayoutOrder = 1
            resRows[1] = none
        end
    end

    local function renderSearch()
        local q = string.match(string.lower(searchBox.Text), "^%s*(.-)%s*$")
        if SearchOpen and q ~= "" then
            if curTab then Pages[curTab].Visible = false end
            resPage.Visible = true
            showResults(q)
        else
            resPage.Visible = false; clearRes()
            if curTab then Pages[curTab].Visible = true end
        end
    end

    setSearch = function(open)
        if SearchOpen == open then return end
        SearchOpen = open
        searchBar.Visible = open
        if open then
            tw(searchBtn, .1, { BackgroundColor3 = ACC, BackgroundTransparency = 0 })
            tw(searchBtnIc, .1, { ImageColor3 = onAcc() })
            searchBox:CaptureFocus()
        else
            tw(searchBtn, .1, { BackgroundColor3 = PANEL, BackgroundTransparency = 0.3 })
            tw(searchBtnIc, .1, { ImageColor3 = SUB })
            searchBox.Text = ""
        end
        renderSearch()
    end
    toggleSearch = function() setSearch(not SearchOpen) end

    searchBox:GetPropertyChangedSignal("Text"):Connect(renderSearch)
    searchBox.FocusLost:Connect(function(enter)
        if enter and resFirst then jumpTo(resFirst) end
    end)
    searchClear.MouseButton1Click:Connect(function()
        searchBox.Text = ""; searchBox:CaptureFocus()
    end)
    for _, tb in ipairs(tabBtns) do
        tb.btn.MouseButton1Click:Connect(function() setSearch(false) end)
    end
    for _, tb in ipairs(tabBtns) do
        tb.btn.MouseButton1Click:Connect(function() selTab(tb.id) end)
        tb.btn.MouseEnter:Connect(function()
            if curTab ~= tb.id then tw(tb.ic, .12, { ImageColor3 = TEXT }); tw(tb.nm, .12, { TextColor3 = TEXT }) end
        end)
        tb.btn.MouseLeave:Connect(function()
            if curTab ~= tb.id then tw(tb.ic, .12, { ImageColor3 = SUB }); tw(tb.nm, .12, { TextColor3 = SUB }) end
        end)
    end

    -- Zoom de apertura inicial
    do
        local s0 = .82; local fp = win.Position
        savedPos = fp; winScale.Scale = s0
        win.Position = UDim2.new(fp.X.Scale, fp.X.Offset + CFG.W * (1 - s0) / 2, fp.Y.Scale, fp.Y.Offset + CFG.H * (1 - s0) / 2)
        local info = TweenInfo.new(.5, BACK, Enum.EasingDirection.Out)
        TweenService:Create(winScale, info, { Scale = 1 }):Play()
        TweenService:Create(win, info, { Position = fp }):Play()
    end
    task.defer(function() selTab(CFG.Tabs[1].id) end)
    return { Pages = Pages, Gui = gui, SelTab = selTab, BgImg = bgImg }
end

-- ══════════════════════════════════════════════════════
-- CONTENIDO DE LAS PESTAÑAS
-- ══════════════════════════════════════════════════════
-- Vista previa de ESP: avatar 3D en un ViewportFrame (modelo por UserId) que gira y se arrastra.
-- El recuadro se proyecta con matemática propia desde la caja del modelo (cámara fija).
-- Si no se puede crear el modelo 3D, queda la miniatura 2D con giro simulado (cos del ángulo).
-- ctl = { esp, glow, box, name, dist = toggles; color = dropdown; thick = slider }
local ESP_COLORS = {
    Color3.fromRGB(255, 105, 180), Color3.fromRGB(235, 64, 64), Color3.fromRGB(70, 210, 110),
    Color3.fromRGB(70, 130, 255),  Color3.fromRGB(255, 255, 255),
}
local function mkEspPreview(p, ctl)
    local IMG, IMG_Y = 196, 24
    local BODY_W, BODY_H = 0.44, 0.94   -- fracción del thumbnail que ocupa el cuerpo; ajustar si el recuadro no calza
    local AUTO, PH, RX = 0.9, 280, 282
    local STAGE, FOV, FILL = 252, 30, 0.78   -- lado del escenario, FOV vertical y fracción de altura que ocupa el modelo
    local open, setOpen = false, nil

    local openBtn = mkButton(p, "Vista previa ESP", true, function() setOpen(not open) end)

    -- Ventana flotante (como la UI principal): arrastrable desde la barra, se cierra con × o con el botón
    local WW, HDR = RX + 14 + 300, 38
    local WH = HDR + PH
    local closing = false
    local pw = fr(UI.Gui, UDim2.new(0, WW, 0, WH), UDim2.new(0.5, -WW / 2, 0.5, -WH / 2), BG, 0)
    corner(pw, 14); stk(pw, STR, 1.5); pw.ZIndex = 35; pw.Visible = false; pw.ClipsDescendants = true
    local pwScale = Instance.new("UIScale"); pwScale.Parent = pw
    local hdr = fr(pw, UDim2.new(1, 0, 0, HDR), nil, PANEL, 0.15)
    fr(pw, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, HDR), STR, 0)
    local hIc = Instance.new("ImageLabel")
    hIc.Image = ICONS["eye"] or ""; hIc.ImageColor3 = ACC
    hIc.BackgroundTransparency = 1; hIc.ScaleType = Enum.ScaleType.Fit
    hIc.Size = UDim2.new(0, 16, 0, 16); hIc.Position = UDim2.new(0, 14, 0.5, -8)
    hIc.Parent = hdr; regAcc(hIc, "ImageColor3")
    local hTitle = lbl(hdr, "Vista previa ESP 3D", 13, TEXT, F.Bold)
    hTitle.Size = UDim2.new(1, -90, 1, 0); hTitle.Position = UDim2.new(0, 38, 0, 0)
    local closeB = Instance.new("TextButton"); closeB.Text = "×"
    closeB.Font = F.Bold; closeB.TextSize = 13; closeB.TextColor3 = SUB
    closeB.BackgroundColor3 = PANEL; closeB.BackgroundTransparency = 0.3
    closeB.Size = UDim2.new(0, 26, 0, 22); closeB.Position = UDim2.new(1, -38, 0.5, -11)
    closeB.AutoButtonColor = false; closeB.Parent = hdr; corner(closeB, 7); stk(closeB, STR, 1)
    closeB.MouseEnter:Connect(function()
        tw(closeB, .1, { BackgroundColor3 = Color3.fromRGB(220, 70, 70), BackgroundTransparency = 0, TextColor3 = WHITE })
    end)
    closeB.MouseLeave:Connect(function()
        tw(closeB, .1, { BackgroundColor3 = PANEL, BackgroundTransparency = 0.3, TextColor3 = SUB })
    end)
    closeB.MouseButton1Click:Connect(function() setOpen(false) end)
    makeDrag(pw, hdr)
    local pv = fr(pw, UDim2.new(1, 0, 0, PH), UDim2.new(0, 0, 0, HDR), WHITE, 1)

    setOpen = function(o)
        open = o
        openBtn.Text = o and "Ocultar vista previa" or "Vista previa ESP"
        if o then
            closing = false
            pwScale.Scale = 0.85; pw.Visible = UI.Open
            tw(pwScale, .32, { Scale = 1 }, BACK)
        else
            closing = true
            tw(pwScale, .16, { Scale = 0.9 })
            task.delay(.18, function() if not open then closing = false end end)
        end
    end

    -- ── Escenario del avatar ──
    local stage = fr(pv, UDim2.new(0, 252, 0, 252), UDim2.new(0, 14, 0, 14), PANEL, 0)
    corner(stage, 12); stk(stage, STR, 1); stage.Active = true; stage.ClipsDescendants = true

    local floorSh = fr(stage, UDim2.new(0, 110, 0, 12), UDim2.new(0.5, 0, 0, IMG_Y + IMG - 8), Color3.new(0, 0, 0), 0.75)
    floorSh.AnchorPoint = Vector2.new(0.5, 0); corner(floorSh, 6); floorSh:SetAttribute("NoFade", true)

    local function capsule()
        local f = fr(stage, UDim2.new(0, 80, 0, 160), UDim2.new(0.5, 0, 0, 0), ESP_COLORS[1], 1)
        f.AnchorPoint = Vector2.new(0.5, 0); corner(f, 999); f:SetAttribute("NoFade", true)
        return f
    end
    local glow2, glow1 = capsule(), capsule()

    local img = Instance.new("ImageLabel")
    img.Image = "rbxthumb://type=Avatar&id=" .. lp.UserId .. "&w=420&h=420"
    img.BackgroundTransparency = 1; img.ScaleType = Enum.ScaleType.Stretch
    img.AnchorPoint = Vector2.new(0.5, 0); img.Size = UDim2.new(0, IMG, 0, IMG)
    img.Position = UDim2.new(0.5, 0, 0, IMG_Y); img.Parent = stage

    -- Visor 3D (cámara fija frente al modelo; el modelo es el que gira)
    local vpf = Instance.new("ViewportFrame")
    vpf.BackgroundTransparency = 1; vpf.Size = UDim2.new(1, 0, 1, 0); vpf.Visible = false
    vpf.Ambient = Color3.fromRGB(170, 170, 182); vpf.LightColor = Color3.fromRGB(255, 255, 255)
    vpf.LightDirection = Vector3.new(0.3, -0.5, 1); vpf.Parent = stage
    local cam = Instance.new("Camera"); cam.FieldOfView = FOV; cam.Parent = vpf
    vpf.CurrentCamera = cam

    local box = fr(stage, UDim2.new(0, 80, 0, IMG * BODY_H), UDim2.new(0.5, 0, 0, IMG_Y), WHITE, 1)
    box.AnchorPoint = Vector2.new(0.5, 0); box:SetAttribute("NoFade", true)
    local boxSt = stk(box, ESP_COLORS[1], 2); boxSt.Transparency = 1; boxSt:SetAttribute("NoFade", true)

    local function tag(txt, y)
        local l = lbl(stage, txt, 11, ESP_COLORS[1], F.Bold, Enum.TextXAlignment.Center)
        l.AnchorPoint = Vector2.new(0.5, 0); l.Size = UDim2.new(1, -16, 0, 16)
        l.Position = UDim2.new(0.5, 0, 0, y); l.TextTransparency = 1
        l.TextStrokeColor3 = Color3.new(0, 0, 0); l.TextStrokeTransparency = 1
        l:SetAttribute("NoFade", true)
        return l
    end
    local nameL = tag(lp.DisplayName, 4)
    local distL = tag("42 m", IMG_Y + IMG + 4)

    -- ── Carga del modelo 3D ──
    local has3D, model3D, camCF, geo3 = false, nil, nil, nil
    local statusL = lbl(stage, "Cargando avatar 3D…", 10, SUB, F.Med, Enum.TextXAlignment.Center)
    statusL.AnchorPoint = Vector2.new(0.5, 0.5); statusL.Size = UDim2.new(1, -16, 0, 16)
    statusL.Position = UDim2.new(0.5, 0, 0.5, 0); statusL:SetAttribute("NoFade", true)

    local function project(v)
        local rel = camCF:PointToObjectSpace(v)
        local k = (-rel.Z) * math.tan(math.rad(FOV) / 2)
        return (rel.X / k * 0.5 + 0.5) * STAGE, (0.5 - rel.Y / k * 0.5) * STAGE
    end
    -- ¿Todas las uniones (Motor6D, Weld…) tienen sus dos partes en su sitio?
    -- Un modelo recién creado por UserId llega con las partes sueltas hasta que se arma dentro del Workspace.
    local function assembled(m)
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("JointInstance") and d.Part0 and d.Part1 then
                local a = d.Part0.CFrame * d.C0
                local b = d.Part1.CFrame * d.C1
                if (a.Position - b.Position).Magnitude > 0.15 then return false end
            end
        end
        return true
    end
    -- Caja del cuerpo (sin accesorios) para encuadrar la cámara y proyectar el recuadro
    local function bodyBounds(m)
        local lo = Vector3.new(math.huge, math.huge, math.huge)
        local hi = Vector3.new(-math.huge, -math.huge, -math.huge)
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("BasePart") and not d:FindFirstAncestorOfClass("Accessory") then
                local s = d.Size
                for sx = -1, 1, 2 do for sy = -1, 1, 2 do for sz = -1, 1, 2 do
                    local v = d.CFrame:PointToWorldSpace(Vector3.new(sx * s.X / 2, sy * s.Y / 2, sz * s.Z / 2))
                    lo = Vector3.new(math.min(lo.X, v.X), math.min(lo.Y, v.Y), math.min(lo.Z, v.Z))
                    hi = Vector3.new(math.max(hi.X, v.X), math.max(hi.Y, v.Y), math.max(hi.Z, v.Z))
                end end end
            end
        end
        return (lo + hi) / 2, hi - lo
    end
    local spinC = Vector3.new(0, 0, 0)   -- eje vertical sobre el que gira el modelo
    local function setup3D(m)
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("BaseScript") or d:IsA("Sound") or d:IsA("ForceField") or d:IsA("BillboardGui") then
                d:Destroy()
            end
        end
        local root = m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart
        if not root then error("sin HumanoidRootPart") end
        m.PrimaryPart = root
        if not assembled(m) then
            -- armar el rig dentro del Workspace (solo local), lejos de todo, con la raíz fija
            for _, d in ipairs(m:GetDescendants()) do
                if d:IsA("BasePart") then d.Anchored = (d == root) end
            end
            m:PivotTo(CFrame.new(0, 10000, 0))
            m.Parent = workspace
            local t0 = os.clock()
            while not assembled(m) and os.clock() - t0 < 3 do task.wait(0.1) end
            local okA = assembled(m)
            m.Parent = nil
            if not okA then error("el rig no se armó (partes sueltas)") end
        end
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("BasePart") then d.Anchored = true end
        end
        m:PivotTo(CFrame.new(0, 0, 0))
        local c, size = bodyBounds(m)
        if not (size.Y > 2 and size.Y < 9 and size.X < 9 and size.Z < 9) then
            error(string.format("tamaño fuera de rango (%.1f, %.1f, %.1f)", size.X, size.Y, size.Z))
        end
        spinC = Vector3.new(c.X, 0, c.Z)
        local dist = (size.Y / 2) / math.tan(math.rad(FOV) / 2) / FILL + size.Z / 2
        camCF = CFrame.new(c + Vector3.new(0, 0, -dist), c)   -- frente del personaje = -Z
        cam.CFrame = camCF
        local x0, y0, x1, y1 = math.huge, math.huge, -math.huge, -math.huge
        for sx = -1, 1, 2 do for sy = -1, 1, 2 do for sz = -1, 1, 2 do
            local px, py = project(c + Vector3.new(sx * size.X / 2, sy * size.Y / 2, sz * size.Z / 2))
            x0, y0, x1, y1 = math.min(x0, px), math.min(y0, py), math.max(x1, px), math.max(y1, py)
        end end end
        if not (x1 > x0 and y1 > y0) or x0 ~= x0 or y0 ~= y0 then error("proyección inválida") end
        geo3 = { cx = (x0 + x1) / 2, top = y0, w = x1 - x0, h = y1 - y0 }
        m.Parent = vpf
        model3D, has3D = m, true
        vpf.Visible = true; img.Visible = false
    end
    local sources = {
        function()   -- modelo por UserId (pose neutra)
            local m = Players:CreateHumanoidModelFromUserId(lp.UserId)
            if typeof(m) == "Instance" and m:IsA("Model") then return m end
        end,
        function()   -- respaldo: clon del personaje actual (conserva la pose del momento)
            local ch = lp.Character
            if not ch then return end
            local was = ch.Archivable; ch.Archivable = true
            local cl = ch:Clone(); ch.Archivable = was
            return cl
        end,
    }
    task.spawn(function()
        for k, make in ipairs(sources) do
            local okM, m = pcall(make)
            if okM and m then
                local okS, err = pcall(setup3D, m)
                if okS then break end
                warn("[UI3R] vista 3D (fuente " .. k .. "): " .. tostring(err))
                pcall(function() m:Destroy() end)
            elseif not okM then
                warn("[UI3R] vista 3D (fuente " .. k .. "): " .. tostring(m))
            end
        end
        if has3D then
            statusL.Visible = false
        else
            statusL.Text = "Modelo 3D no disponible · imagen 2D"
            task.delay(4, function() if statusL.Parent then statusL.Visible = false end end)
        end
    end)

    -- ── Rotación (arrastre + inercia + giro automático) ──
    local ang, vel, autoDir = 0, AUTO, 1
    local dragging, lastX, lastT = false, 0, 0
    stage.InputBegan:Connect(function(i)
        if isPress(i) then dragging = true; lastX = i.Position.X; lastT = os.clock() end
    end)
    Input.Changed[#Input.Changed + 1] = function(i)
        if not dragging or not isMove(i) then return end
        local now = os.clock()
        local dang = (i.Position.X - lastX) * 0.015
        ang = ang + dang
        vel = math.clamp(vel + (dang / math.max(now - lastT, 1 / 120) - vel) * 0.4, -9, 9)
        lastX, lastT = i.Position.X, now
    end
    Input.Ended[#Input.Ended + 1] = function(i)
        if dragging and isPress(i) then dragging = false; autoDir = (vel >= 0) and 1 or -1 end
    end

    -- ── Panel derecho: opciones ──
    local title = lbl(pv, "VISTA PREVIA 3D  ·  arrastra el avatar para girarlo", 10, ACC, F.Bold)
    title.Size = UDim2.new(1, -(RX + 14), 0, 16); title.Position = UDim2.new(0, RX, 0, 14)
    regAcc(title, "TextColor3")

    local tg  = { glow = 0, box = 0, name = 0, dist = 0 }
    local cur = { glow = 0, box = 0, name = 0, dist = 0 }
    local rowPaint, swPaint = {}, {}
    local refresh

    for k, it in ipairs(ctl.t) do
        local obj = it.obj
        local row = fr(pv, UDim2.new(1, -(RX + 14), 0, 30), UDim2.new(0, RX, 0, 36 + (k - 1) * 34), PANEL, 0)
        corner(row, 8); local rs = stk(row, STR, 1)
        local ic = Instance.new("ImageLabel")
        ic.Image = ICONS[it.icon] or ""; ic.ImageColor3 = ACC
        ic.BackgroundTransparency = 1; ic.ScaleType = Enum.ScaleType.Fit
        ic.Size = UDim2.new(0, 14, 0, 14); ic.Position = UDim2.new(0, 12, 0.5, -7)
        ic.Parent = row; regAcc(ic, "ImageColor3")
        local rl = lbl(row, it.label, 12, TEXT, F.Med)
        rl.Size = UDim2.new(1, -90, 1, 0); rl.Position = UDim2.new(0, 34, 0, 0)
        local track = fr(row, UDim2.new(0, 36, 0, 18), UDim2.new(1, -48, 0.5, -9), STR, 0); corner(track, 9)
        local knob = fr(track, UDim2.new(0, 14, 0, 14), UDim2.new(0, 2, 0.5, -7), WHITE, 0)
        corner(knob, 7); stk(knob, STR, 1)
        local ov = Instance.new("TextButton"); ov.Text = ""; ov.BackgroundTransparency = 1
        ov.Size = UDim2.new(1, 0, 1, 0); ov.Parent = row
        ov.MouseEnter:Connect(function() tw(rs, .1, { Color = ACC }) end)
        ov.MouseLeave:Connect(function() tw(rs, .1, { Color = STR }) end)
        ov.MouseButton1Click:Connect(function() obj.Set(not obj.Get()) end)
        rowPaint[k] = function(anim)
            local v = obj.Get()
            local kx = v and UDim2.new(1, -16, 0.5, -7) or UDim2.new(0, 2, 0.5, -7)
            if anim then
                tw(knob, .18, { Position = kx }, BACK); tw(track, .16, { BackgroundColor3 = v and ACC or STR })
            else
                knob.Position = kx; track.BackgroundColor3 = v and ACC or STR
            end
            rl.TextColor3 = (k == 1 or ctl.t[1].obj.Get()) and TEXT or SUB
        end
        bindFlag(obj.key, function() refresh(true) end)
    end

    local colY = 36 + #ctl.t * 34 + 4
    local colRow = fr(pv, UDim2.new(1, -(RX + 14), 0, 28), UDim2.new(0, RX, 0, colY), PANEL, 0)
    corner(colRow, 8); stk(colRow, STR, 1)
    local colL = lbl(colRow, "Color", 12, TEXT, F.Med)
    colL.Size = UDim2.new(0, 60, 1, 0); colL.Position = UDim2.new(0, 14, 0, 0)
    for k, c in ipairs(ESP_COLORS) do
        local sw = fr(colRow, UDim2.new(0, 18, 0, 18), UDim2.new(0, 76 + (k - 1) * 28, 0.5, -9), c, 0)
        corner(sw, 9)
        local st = stk(sw, STR, 1)
        local ob = Instance.new("TextButton"); ob.Text = ""; ob.BackgroundTransparency = 1
        ob.Size = UDim2.new(1, 0, 1, 0); ob.Parent = sw
        ob.MouseButton1Click:Connect(function()
            ctl.color.Set(k); fire(ctl.color.key, k)
        end)
        swPaint[k] = function()
            local on = (ctl.color.Get() == k)
            st.Color = on and TEXT or STR; st.Thickness = on and 2.5 or 1
        end
    end
    bindFlag(ctl.color.key, function() refresh(true) end)
    bindFlag(ctl.thick.key, function() refresh(true) end)

    local btnRow = fr(pv, UDim2.new(1, -(RX + 14), 0, 26), UDim2.new(0, RX, 0, colY + 28 + 8), WHITE, 1)
    local bl = Instance.new("UIListLayout"); bl.FillDirection = Enum.FillDirection.Horizontal
    bl.Padding = UDim.new(0, 6); bl.SortOrder = Enum.SortOrder.LayoutOrder; bl.Parent = btnRow
    local function mkSmall(txt, w, order, fn)
        local b = Instance.new("TextButton"); b.Text = txt; b.Font = F.Bold; b.TextSize = 11
        b.TextColor3 = TEXT; b.BackgroundColor3 = PANEL; b.AutoButtonColor = false
        b.Size = UDim2.new(0, w, 1, 0); b.LayoutOrder = order; b.Parent = btnRow
        corner(b, 8); local s = stk(b, STR, 1); press(b)
        b.MouseEnter:Connect(function() tw(b, .1, { BackgroundColor3 = STR }); tw(s, .1, { Color = ACC }) end)
        b.MouseLeave:Connect(function() tw(b, .1, { BackgroundColor3 = PANEL }); tw(s, .1, { Color = STR }) end)
        b.MouseButton1Click:Connect(fn)
        return b
    end
    mkSmall("Activar todo", 110, 1, function() for _, it in ipairs(ctl.t) do it.obj.Set(true) end end)
    mkSmall("Apagar todo", 110, 2, function() for _, it in ipairs(ctl.t) do it.obj.Set(false) end end)
    mkSmall("◀", 36, 3, function() vel = -6; autoDir = -1 end)
    mkSmall("▶", 36, 4, function() vel = 6; autoDir = 1 end)

    -- ── Estado → visual ──
    refresh = function(anim)
        local on = ctl.esp.Get()
        tg.glow = (on and ctl.glow.Get()) and 1 or 0
        tg.box  = (on and ctl.box.Get()) and 1 or 0
        tg.name = (on and ctl.name.Get()) and 1 or 0
        tg.dist = (on and ctl.dist.Get()) and 1 or 0
        local col = ESP_COLORS[ctl.color.Get()] or ESP_COLORS[1]
        glow1.BackgroundColor3 = col; glow2.BackgroundColor3 = col
        boxSt.Color = col; nameL.TextColor3 = col; distL.TextColor3 = col
        boxSt.Thickness = math.clamp(ctl.thick.Get(), 1, 6)
        for _, f in ipairs(rowPaint) do f(anim) end
        for _, f in ipairs(swPaint) do f() end
    end
    refresh(false)
    for key, v in pairs(tg) do cur[key] = v end
    Theme.L[#Theme.L + 1] = function() refresh(false) end
    Theme.AccL[#Theme.AccL + 1] = function() refresh(false) end

    -- ── Animación (ticker central) ──
    local t = 0
    Ticker.add(function(dt)
        local show = (open or closing) and UI.Open
        if pw.Visible ~= show then pw.Visible = show end
        if not show then return end
        t = t + dt
        if not dragging then
            vel = vel + (AUTO * autoDir - vel) * math.min(1, dt * 1.5)
            ang = ang + vel * dt
        end
        local cx, by, bw, bh
        if has3D then
            model3D:PivotTo(CFrame.new(spinC) * CFrame.Angles(0, ang, 0) * CFrame.new(-spinC))
            cx, by, bw, bh = geo3.cx, geo3.top - 3, geo3.w + 6, geo3.h + 6
        else
            local c = math.cos(ang)
            local w = math.max(0.1, math.abs(c))
            img.Size = UDim2.new(0, IMG * w, 0, IMG)
            img.ImageColor3 = (c < 0) and Color3.fromRGB(140, 140, 155) or WHITE
            cx, bw, bh = STAGE / 2, BODY_W * IMG * w + 10, IMG * BODY_H + 6
            by = IMG_Y + (IMG - IMG * BODY_H) / 2 - 3
        end
        box.Size = UDim2.new(0, bw, 0, bh); box.Position = UDim2.new(0, cx, 0, by)
        glow1.Size = UDim2.new(0, bw + 16, 0, bh + 16); glow1.Position = UDim2.new(0, cx, 0, by - 8)
        glow2.Size = UDim2.new(0, bw + 36, 0, bh + 36); glow2.Position = UDim2.new(0, cx, 0, by - 18)
        nameL.Position = UDim2.new(0.5, 0, 0, math.max(2, by - 19))
        distL.Position = UDim2.new(0.5, 0, 0, math.min(STAGE - 18, by + bh + 3))
        local k = math.min(1, dt * 12)
        for key in pairs(cur) do cur[key] = cur[key] + (tg[key] - cur[key]) * k end
        local pulse = 0.5 + 0.5 * math.sin(t * 2.4)
        glow1.BackgroundTransparency = 1 - cur.glow * (0.30 + 0.10 * pulse)
        glow2.BackgroundTransparency = 1 - cur.glow * (0.14 + 0.08 * pulse)
        boxSt.Transparency = 1 - cur.box
        nameL.TextTransparency = 1 - cur.name; nameL.TextStrokeTransparency = 1 - cur.name * 0.5
        distL.TextTransparency = 1 - cur.dist; distL.TextStrokeTransparency = 1 - cur.dist * 0.5
    end)
end

-- Vista previa de partes objetivo: avatar 3D inmóvil; las partes marcadas se resaltan.
-- Los rectángulos se proyectan desde las partes reales del modelo (cámara fija) y también se pueden pulsar.
-- bs = objeto devuelto por mkBodySelect.
local PART_MAP = {
    Head  = { "Head" },
    Torso = { "UpperTorso", "LowerTorso", "Torso" },
    LAr   = { "LeftUpperArm", "LeftLowerArm", "Left Arm" },
    RAr   = { "RightUpperArm", "RightLowerArm", "Right Arm" },
    LLeg  = { "LeftUpperLeg", "LeftLowerLeg", "Left Leg" },
    RLeg  = { "RightUpperLeg", "RightLowerLeg", "Right Leg" },
    LHand = { "LeftHand" },  RHand = { "RightHand" },
    LFoot = { "LeftFoot" },  RFoot = { "RightFoot" },
}
local function avAssembled(m)
    for _, d in ipairs(m:GetDescendants()) do
        if d:IsA("JointInstance") and d.Part0 and d.Part1 then
            local a = d.Part0.CFrame * d.C0
            local b = d.Part1.CFrame * d.C1
            if (a.Position - b.Position).Magnitude > 0.15 then return false end
        end
    end
    return true
end
local function avBodyBounds(m)
    local lo = Vector3.new(math.huge, math.huge, math.huge)
    local hi = Vector3.new(-math.huge, -math.huge, -math.huge)
    for _, d in ipairs(m:GetDescendants()) do
        if d:IsA("BasePart") and not d:FindFirstAncestorOfClass("Accessory") then
            local s = d.Size
            for sx = -1, 1, 2 do for sy = -1, 1, 2 do for sz = -1, 1, 2 do
                local v = d.CFrame:PointToWorldSpace(Vector3.new(sx * s.X / 2, sy * s.Y / 2, sz * s.Z / 2))
                lo = Vector3.new(math.min(lo.X, v.X), math.min(lo.Y, v.Y), math.min(lo.Z, v.Z))
                hi = Vector3.new(math.max(hi.X, v.X), math.max(hi.Y, v.Y), math.max(hi.Z, v.Z))
            end end end
        end
    end
    return (lo + hi) / 2, hi - lo
end

local function mkPartsPreview(p, bs)
    local STAGE, FOV, FILL, PH, RX = 252, 30, 0.80, 280, 282
    local WW, HDR = RX + 14 + 328, 38
    local WH = HDR + PH
    local open, closing, setOpen = false, false, nil
    local load

    local openBtn = mkButton(p, "Vista previa de partes", true, function() setOpen(not open) end)

    -- ── Ventana flotante ──
    local pw = fr(UI.Gui, UDim2.new(0, WW, 0, WH), UDim2.new(0.5, -WW / 2, 0.5, -WH / 2), BG, 0)
    corner(pw, 14); stk(pw, STR, 1.5); pw.ZIndex = 36; pw.Visible = false; pw.ClipsDescendants = true
    local pwScale = Instance.new("UIScale"); pwScale.Parent = pw
    local hdr = fr(pw, UDim2.new(1, 0, 0, HDR), nil, PANEL, 0.15)
    fr(pw, UDim2.new(1, 0, 0, 1), UDim2.new(0, 0, 0, HDR), STR, 0)
    local hIc = Instance.new("ImageLabel")
    hIc.Image = ICONS["scan"] or ""; hIc.ImageColor3 = ACC
    hIc.BackgroundTransparency = 1; hIc.ScaleType = Enum.ScaleType.Fit
    hIc.Size = UDim2.new(0, 16, 0, 16); hIc.Position = UDim2.new(0, 14, 0.5, -8)
    hIc.Parent = hdr; regAcc(hIc, "ImageColor3")
    local hTitle = lbl(hdr, "Partes objetivo", 13, TEXT, F.Bold)
    hTitle.Size = UDim2.new(1, -90, 1, 0); hTitle.Position = UDim2.new(0, 38, 0, 0)
    local closeB = Instance.new("TextButton"); closeB.Text = "×"
    closeB.Font = F.Bold; closeB.TextSize = 13; closeB.TextColor3 = SUB
    closeB.BackgroundColor3 = PANEL; closeB.BackgroundTransparency = 0.3
    closeB.Size = UDim2.new(0, 26, 0, 22); closeB.Position = UDim2.new(1, -38, 0.5, -11)
    closeB.AutoButtonColor = false; closeB.Parent = hdr; corner(closeB, 7); stk(closeB, STR, 1)
    closeB.MouseEnter:Connect(function()
        tw(closeB, .1, { BackgroundColor3 = Color3.fromRGB(220, 70, 70), BackgroundTransparency = 0, TextColor3 = WHITE })
    end)
    closeB.MouseLeave:Connect(function()
        tw(closeB, .1, { BackgroundColor3 = PANEL, BackgroundTransparency = 0.3, TextColor3 = SUB })
    end)
    closeB.MouseButton1Click:Connect(function() setOpen(false) end)
    makeDrag(pw, hdr)
    local pv = fr(pw, UDim2.new(1, 0, 0, PH), UDim2.new(0, 0, 0, HDR), WHITE, 1)

    setOpen = function(o)
        open = o
        openBtn.Text = o and "Ocultar vista previa" or "Vista previa de partes"
        if o then
            closing = false
            pwScale.Scale = 0.85; pw.Visible = UI.Open
            tw(pwScale, .32, { Scale = 1 }, BACK)
            load()
        else
            closing = true
            tw(pwScale, .16, { Scale = 0.9 })
            task.delay(.18, function() if not open then closing = false end end)
        end
    end

    -- ── Escenario 3D (inmóvil) ──
    local stage = fr(pv, UDim2.new(0, STAGE, 0, STAGE), UDim2.new(0, 14, 0, 14), PANEL, 0)
    corner(stage, 12); stk(stage, STR, 1); stage.ClipsDescendants = true

    local vpf = Instance.new("ViewportFrame")
    vpf.BackgroundTransparency = 1; vpf.Size = UDim2.new(1, 0, 1, 0); vpf.Visible = false
    vpf.Ambient = Color3.fromRGB(170, 170, 182); vpf.LightColor = Color3.fromRGB(255, 255, 255)
    vpf.LightDirection = Vector3.new(0.3, -0.5, 1); vpf.Parent = stage
    local cam = Instance.new("Camera"); cam.FieldOfView = FOV; cam.Parent = vpf
    vpf.CurrentCamera = cam

    local statusL = lbl(stage, "Cargando avatar 3D…", 10, SUB, F.Med, Enum.TextXAlignment.Center)
    statusL.AnchorPoint = Vector2.new(0.5, 0.5); statusL.Size = UDim2.new(1, -16, 0, 16)
    statusL.Position = UDim2.new(0.5, 0, 0.5, 0); statusL.Visible = false
    local countL = lbl(stage, "", 10, SUB, F.Med, Enum.TextXAlignment.Center)
    countL.AnchorPoint = Vector2.new(0.5, 1); countL.Size = UDim2.new(1, -16, 0, 14)
    countL.Position = UDim2.new(0.5, 0, 1, -6)

    local loaded, loading, camCF = false, false, nil
    local ovs, hoverKey = {}, nil
    local refreshCount

    local function project(v)
        local rel = camCF:PointToObjectSpace(v)
        local k = (-rel.Z) * math.tan(math.rad(FOV) / 2)
        return (rel.X / k * 0.5 + 0.5) * STAGE, (0.5 - rel.Y / k * 0.5) * STAGE
    end

    local function buildOverlays(rects)
        for k, part in ipairs(bs.Parts) do
            local r = rects[part.key]
            if r then
                local x0, y0, x1, y1 = r[1] - 2, r[2] - 2, r[3] + 2, r[4] + 2
                local f = fr(stage, UDim2.new(0, x1 - x0, 0, y1 - y0), UDim2.new(0, x0, 0, y0), ACC, 1)
                corner(f, 6); regAcc(f, "BackgroundColor3")
                local st = stk(f, ACC, 2); st.Transparency = 1; regAcc(st, "Color")
                local hit = Instance.new("TextButton"); hit.Text = ""; hit.BackgroundTransparency = 1
                hit.Size = UDim2.new(1, 0, 1, 0); hit.Parent = f
                local o = { f = f, st = st, a = 0, h = 0, hov = false, idx = k }
                ovs[part.key] = o
                hit.MouseEnter:Connect(function() o.hov = true; hoverKey = part.key; refreshCount() end)
                hit.MouseLeave:Connect(function()
                    o.hov = false
                    if hoverKey == part.key then hoverKey = nil end
                    refreshCount()
                end)
                hit.MouseButton1Click:Connect(function() bs.SetPart(part.key, not bs.IsSelected(part.key)) end)
                o.a = bs.IsSelected(part.key) and 1 or 0
            end
        end
    end

    local function setup3D(m)
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("BaseScript") or d:IsA("Sound") or d:IsA("ForceField") or d:IsA("BillboardGui") then
                d:Destroy()
            end
        end
        local root = m:FindFirstChild("HumanoidRootPart") or m.PrimaryPart
        if not root then error("sin HumanoidRootPart") end
        m.PrimaryPart = root
        if not avAssembled(m) then
            for _, d in ipairs(m:GetDescendants()) do
                if d:IsA("BasePart") then d.Anchored = (d == root) end
            end
            m:PivotTo(CFrame.new(0, 10000, 0))
            m.Parent = workspace
            local t0 = os.clock()
            while not avAssembled(m) and os.clock() - t0 < 3 do task.wait(0.1) end
            local okA = avAssembled(m)
            m.Parent = nil
            if not okA then error("el rig no se armó (partes sueltas)") end
        end
        for _, d in ipairs(m:GetDescendants()) do
            if d:IsA("BasePart") then d.Anchored = true end
        end
        m:PivotTo(CFrame.new(0, 0, 0))
        local c, size = avBodyBounds(m)
        if not (size.Y > 2 and size.Y < 9 and size.X < 9 and size.Z < 9) then
            error(string.format("tamaño fuera de rango (%.1f, %.1f, %.1f)", size.X, size.Y, size.Z))
        end
        local dist = (size.Y / 2) / math.tan(math.rad(FOV) / 2) / FILL + size.Z / 2
        camCF = CFrame.new(c + Vector3.new(0, 0, -dist), c)   -- frente del personaje = -Z
        cam.CFrame = camCF
        local rects = {}
        for key, names in pairs(PART_MAP) do
            local x0, y0, x1, y1 = math.huge, math.huge, -math.huge, -math.huge
            local found = false
            for _, d in ipairs(m:GetDescendants()) do
                if d:IsA("BasePart") and table.find(names, d.Name) and not d:FindFirstAncestorOfClass("Accessory") then
                    found = true
                    local s = d.Size
                    for sx = -1, 1, 2 do for sy = -1, 1, 2 do for sz = -1, 1, 2 do
                        local px, py = project(d.CFrame:PointToWorldSpace(Vector3.new(sx * s.X / 2, sy * s.Y / 2, sz * s.Z / 2)))
                        x0, y0, x1, y1 = math.min(x0, px), math.min(y0, py), math.max(x1, px), math.max(y1, py)
                    end end end
                end
            end
            if found and x1 > x0 and y1 > y0 and x0 == x0 and y0 == y0 then rects[key] = { x0, y0, x1, y1 } end
        end
        if next(rects) == nil then error("no se encontraron partes del cuerpo") end
        m.Parent = vpf
        vpf.Visible = true; loaded = true
        buildOverlays(rects)
    end

    local sources = {
        function()   -- modelo por UserId (pose neutra)
            local m = Players:CreateHumanoidModelFromUserId(lp.UserId)
            if typeof(m) == "Instance" and m:IsA("Model") then return m end
        end,
        function()   -- respaldo: clon del personaje actual
            local ch = lp.Character
            if not ch then return end
            local was = ch.Archivable; ch.Archivable = true
            local cl = ch:Clone(); ch.Archivable = was
            return cl
        end,
    }
    load = function()
        if loaded or loading then return end
        loading = true
        statusL.Text = "Cargando avatar 3D…"; statusL.Visible = true
        task.spawn(function()
            for k, make in ipairs(sources) do
                local okM, m = pcall(make)
                if okM and m then
                    local okS, err = pcall(setup3D, m)
                    if okS then break end
                    warn("[UI3R] partes 3D (fuente " .. k .. "): " .. tostring(err))
                    pcall(function() m:Destroy() end)
                elseif not okM then
                    warn("[UI3R] partes 3D (fuente " .. k .. "): " .. tostring(m))
                end
            end
            loading = false
            if loaded then statusL.Visible = false
            else statusL.Text = "Modelo 3D no disponible · se reintenta al reabrir" end
        end)
    end

    refreshCount = function()
        local hp
        if hoverKey then
            for _, part in ipairs(bs.Parts) do if part.key == hoverKey then hp = part.label end end
        end
        if hp then countL.Text = hp; countL.TextColor3 = TEXT; return end
        local n, last = 0, nil
        for _, part in ipairs(bs.Parts) do
            if bs.IsSelected(part.key) then n = n + 1; last = part.label end
        end
        countL.TextColor3 = SUB
        countL.Text = (n == 0) and "Ninguna parte seleccionada" or (n == 1 and last or (n .. " partes seleccionadas"))
    end

    -- ── Panel derecho: lista de partes + presets ──
    local title = lbl(pv, "PARTES OBJETIVO  ·  haz clic en el avatar o en la lista", 10, ACC, F.Bold)
    title.Size = UDim2.new(0, 328, 0, 16); title.Position = UDim2.new(0, RX, 0, 14)
    regAcc(title, "TextColor3")

    local paints = {}
    for k, part in ipairs(bs.Parts) do
        local col, rw = (k - 1) % 2, math.floor((k - 1) / 2)
        local row = fr(pv, UDim2.new(0, 161, 0, 30), UDim2.new(0, RX + col * 167, 0, 36 + rw * 34), PANEL, 0)
        corner(row, 8); local rs = stk(row, STR, 1)
        local box = fr(row, UDim2.new(0, 16, 0, 16), UDim2.new(0, 10, 0.5, -8), STR, 0.4)
        corner(box, 4); local bst = stk(box, STR, 1.5)
        local chk = lbl(box, "✓", 11, WHITE, F.Bold, Enum.TextXAlignment.Center)
        chk.Size = UDim2.new(1, 0, 1, 0); chk.TextTransparency = 1; regOn(chk, "TextColor3")
        local pl = lbl(row, part.label, 12, TEXT, F.Med)
        pl.Size = UDim2.new(1, -38, 1, 0); pl.Position = UDim2.new(0, 34, 0, 0)
        local ov = Instance.new("TextButton"); ov.Text = ""; ov.BackgroundTransparency = 1
        ov.Size = UDim2.new(1, 0, 1, 0); ov.Parent = row
        ov.MouseButton1Click:Connect(function() bs.SetPart(part.key, not bs.IsSelected(part.key)) end)
        ov.MouseEnter:Connect(function() tw(rs, .1, { Color = ACC }) end)
        ov.MouseLeave:Connect(function() tw(rs, .1, { Color = STR }) end)
        paints[k] = function(anim)
            local on = bs.IsSelected(part.key)
            if anim then
                tw(box, .14, { BackgroundColor3 = on and ACC or STR, BackgroundTransparency = on and 0 or 0.4 })
                tw(bst, .14, { Color = on and ACC or STR }); tw(chk, .1, { TextTransparency = on and 0 or 1 })
            else
                box.BackgroundColor3 = on and ACC or STR; box.BackgroundTransparency = on and 0 or 0.4
                bst.Color = on and ACC or STR; chk.TextTransparency = on and 0 or 1
            end
        end
    end

    local presetRow = fr(pv, UDim2.new(0, 328, 0, 26), UDim2.new(0, RX, 0, 36 + 5 * 34 + 4), WHITE, 1)
    local pl2 = Instance.new("UIListLayout"); pl2.FillDirection = Enum.FillDirection.Horizontal
    pl2.SortOrder = Enum.SortOrder.LayoutOrder; pl2.Padding = UDim.new(0, 6); pl2.Parent = presetRow
    local presets = {
        { l = "Cabeza",    k = { "Head" } },
        { l = "Cab+Torso", k = { "Head", "Torso" } },
        { l = "Manos",     k = { "LHand", "RHand" } },
        { l = "Pies",      k = { "LFoot", "RFoot" } },
        { l = "Todo",      k = { "Head", "Torso", "LAr", "RAr", "LLeg", "RLeg", "LHand", "RHand", "LFoot", "RFoot" } },
        { l = "Nada",      k = {} },
    }
    for k, pr in ipairs(presets) do
        local qb = Instance.new("TextButton"); qb.Text = pr.l; qb.LayoutOrder = k
        qb.Font = F.Med; qb.TextSize = 10; qb.TextColor3 = SUB
        qb.BackgroundColor3 = STR; qb.BackgroundTransparency = 0.4; qb.Size = UDim2.new(0, 0, 1, 0)
        qb.AutoButtonColor = false; qb.AutomaticSize = Enum.AutomaticSize.X; qb.Parent = presetRow; corner(qb, 6)
        local pd = Instance.new("UIPadding"); pd.PaddingLeft = UDim.new(0, 9); pd.PaddingRight = UDim.new(0, 9); pd.Parent = qb
        qb.MouseButton1Click:Connect(function() bs.SetAll(pr.k) end)
        qb.MouseEnter:Connect(function() tw(qb, .1, { BackgroundColor3 = ACC, BackgroundTransparency = 0, TextColor3 = onAcc() }) end)
        qb.MouseLeave:Connect(function() tw(qb, .1, { BackgroundColor3 = STR, BackgroundTransparency = 0.4, TextColor3 = SUB }) end)
    end

    local function refreshAll(anim)
        for _, f in ipairs(paints) do f(anim) end
        refreshCount()
    end
    refreshAll(false)
    bs.OnChange(function() refreshAll(true) end)
    Theme.L[#Theme.L + 1] = function() refreshAll(false) end
    Theme.AccL[#Theme.AccL + 1] = function() refreshAll(false) end

    -- ── Animación de resaltado (ticker central) ──
    local t = 0
    Ticker.add(function(dt)
        local show = (open or closing) and UI.Open
        if pw.Visible ~= show then pw.Visible = show end
        if not show then return end
        t = t + dt
        local k = math.min(1, dt * 12)
        for key, o in pairs(ovs) do
            local target = bs.IsSelected(key) and 1 or 0
            o.a = o.a + (target - o.a) * k
            o.h = o.h + ((o.hov and 1 or 0) - o.h) * k
            local pulse = 0.5 + 0.5 * math.sin(t * 2.4 + o.idx)
            o.f.BackgroundTransparency = 1 - (o.a * (0.42 + 0.10 * pulse) + (1 - o.a) * o.h * 0.12)
            o.st.Transparency = 1 - math.max(o.a, o.h * 0.55)
        end
    end)
end

-- ── Contador global de ejecuciones (Cloudflare Worker) ──
local function counterCall(method, path)
    local base = CFG.CounterURL
    if not base or base == "" then return nil end
    local res = httpRequest({ Url = base .. path, Method = method, Headers = { ["Accept"] = "application/json" } })
    if not res or res.StatusCode ~= 200 or type(res.Body) ~= "string" then return nil end
    local ok, d = pcall(function() return HttpService:JSONDecode(res.Body) end)
    if ok and type(d) == "table" and tonumber(d.total) then return tonumber(d.total) end
    return nil
end
local function fmtNum(n)
    local s = string.reverse(tostring(math.floor(n)))
    s = string.gsub(s, "(%d%d%d)", "%1,")
    s = string.reverse(s)
    return (string.gsub(s, "^,", ""))
end

local function populate(pages, gui, bgImg)

    -- ── PLAYER ──
    do local p = pages.player
        sec(p, "Movimiento", "navigation")
        mkToggle(p, "Speed Hack", false, nil, "zap")
        mkSlider(p, "Walk Speed", 16, 200, 16)
        mkToggle(p, "Fly", false, nil, "rocket")
        mkSlider(p, "Fly Speed", 10, 150, 50)
        mkToggle(p, "Infinite Jump", false, nil, "navigation")
        sec(p, "Utilidad", "sliders")
        mkToggle(p, "Noclip", false, nil, "ghost")
        mkToggle(p, "God Mode", false, nil, "shield")
        mkToggle(p, "Anti-AFK", false, nil, "activity")
    end

    -- ── COMBAT ──
    do local p = pages.combat
        sec(p, "Silent Aim", "scan")
        mkToggle(p, "Silent Aim", false, nil, "crosshair")
        mkToggle(p, "Silent Aim (FOV)", false, nil, "target")
        mkSlider(p, "FOV Silent Aim", 10, 800, 120)
        mkToggle(p, "Mostrar FOV", false, nil, "eye")
        local bodySel = mkBodySelect(p, function(parts) end)
        mkPartsPreview(p, bodySel)
        sec(p, "Auto Shoot", "crosshair")
        mkToggle(p, "Auto Shoot (Normal)", false, nil, "crosshair")
        mkToggle(p, "Auto Shoot (Agresivo)", false, nil, "flame")
        mkDropdown(p, "Parte objetivo", { "Cabeza", "Torso", "Cuerpo completo" }, 1, nil, "target")
        mkToggle(p, "Equipar pistola", false, nil, "swords")
        sec(p, "Hitbox", "scale")
        mkToggle(p, "Expand Hitbox", false, nil, "scale")
        mkToggle(p, "Hitbox invisible", false, nil, "eye-off")
        mkSlider(p, "Hitbox Size", 1, 28, 3.5, nil, function(v) return string.format("%.1f", v) end)
    end

    -- ── KILL ALL ──
    do local p = pages.killall
        sec(p, "Kill All", "skull")
        mkToggle(p, "Kill All", false, nil, "skull")
        local info = card(p, 52)
        local al = lbl(info, "Aproxima por debajo del mapa y ataca\ncon el cuchillo equipado automáticamente", 11, SUB, F.Reg)
        al.TextWrapped = true; al.Size = UDim2.new(1, -28, 1, 0); al.Position = UDim2.new(0, 14, 0, 0)
        sec(p, "Auto Teleport", "zap")
        mkToggle(p, "Auto Teleport (Main)", false, nil, "zap")
        mkToggle(p, "Auto Teleport (Alt)", false, nil, "zap")
        mkDropdown(p, "Tipo de duelo", { "1v1", "2v2", "3v3", "4v4" }, 1, nil, "swords")
        mkDropdown(p, "Fila", { "Right Platforms", "Left Platforms" }, 1, nil, "list")
    end

    -- ── ESP ──
    do local p = pages.esp
        sec(p, "ESP Visuals", "eye")
        local tEsp  = mkToggle(p, "ESP activo", false, nil, "eye")
        local tGlow = mkToggle(p, "Resplandor", true, nil, "sparkles")
        local tBox  = mkToggle(p, "Box ESP", false, nil, "scan")
        local tName = mkToggle(p, "Nombre", false, nil, "tag")
        local tDist = mkToggle(p, "Distancia", false, nil, "ruler")
        mkSlider(p, "Rango", 50, 2000, 500)
        sec(p, "Opciones", "filter")
        local dCol   = mkDropdown(p, "Color ESP", { "Rosa", "Rojo", "Verde", "Azul", "Blanco" }, 1, nil, "palette")
        local sThick = mkSlider(p, "Grosor", 1, 6, 2, nil, function(v) return string.format("%.1f", v) end)
        sec(p, "Vista previa", "scan")
        mkEspPreview(p, {
            esp = tEsp, glow = tGlow, box = tBox, name = tName, dist = tDist,
            color = dCol, thick = sThick,
            t = {
                { obj = tEsp,  label = "ESP activo", icon = "eye" },
                { obj = tGlow, label = "Resplandor", icon = "sparkles" },
                { obj = tBox,  label = "Box ESP",    icon = "scan" },
                { obj = tName, label = "Nombre",     icon = "tag" },
                { obj = tDist, label = "Distancia",  icon = "ruler" },
            },
        })
    end

    -- ── VISUAL ──
    do local p = pages.visual
        sec(p, "Presets de iluminación", "sun")
        mkToggle(p, "Noche Sangrienta", false, nil, "moon")
        mkToggle(p, "Atardecer Fantástico", false, nil, "sun")
        mkToggle(p, "Sin Vida", false, nil, "skull")
        mkToggle(p, "El Final", false, nil, "flame")
        mkToggle(p, "Skype", false, nil, "phone")
        sec(p, "Cámara", "camera")
        mkSlider(p, "FOV Cámara", 70, 120, 70)
        mkToggle(p, "Fullbright", false, nil, "sun")
        mkToggle(p, "Remove Fog", false, nil, "wind")
        sec(p, "Identidad", "fingerprint")
        mkToggle(p, "Nombre Falso", false, nil, "edit")
        mkToggle(p, "Invisible", false, nil, "eye-off")
    end

    -- ── ANIMACIONES ──
    do local p = pages.anims
        sec(p, "Paquete completo", "package")
        mkDropdown(p, "Animación", { "Old School", "Adidas Sports", "Ninja", "Robot", "Zombie", "Mage", "Vampire", "Levitation", "Cartoon" }, 1, nil, "play")
        mkButton(p, "Aplicar paquete", true, function() Notify("Paquete de animación aplicado", "success") end)
        mkButton(p, "Restaurar animaciones default", false, function() Notify("Animaciones restauradas", "success") end)
        sec(p, "Mezclador", "shuffle")
        local mixOpts = { "Default", "Old School", "Ninja", "Zombie", "Robot" }
        mkDropdown(p, "Reposo", mixOpts, 1, nil, "moon")
        mkDropdown(p, "Caminar", mixOpts, 1, nil, "compass")
        mkDropdown(p, "Correr", mixOpts, 1, nil, "rocket")
        mkDropdown(p, "Saltar", mixOpts, 1, nil, "zap")
        mkButton(p, "Combinar y aplicar", true, function() Notify("Mezcla aplicada", "success") end)
    end

    -- ── SOUNDS ──
    do local p = pages.sounds
        sec(p, "Kill Sound", "bell")
        mkToggle(p, "Sonido de kill", false, nil, "bell")
        mkDropdown(p, "Sonido", { "Onichaaan", "Omagaaa", "Campana meme", "Risa anime", "Headshot" }, 1, nil, "music")
        sec(p, "Disparo y recarga", "sync")
        mkToggle(p, "Sonido de disparo", false, nil, "volume")
        mkDropdown(p, "Pack de sonido", { "Revolver + Recarga", "Magia de Anime", "Láser" }, 1, nil, "radio")
        sec(p, "Música", "music")
        mkToggle(p, "Reproductor de música", false, nil, "music")
        local musicInfo = card(p, 44)
        local nowLbl = lbl(musicInfo, "Sin canción", 12, TEXT, F.Med)
        nowLbl.Size = UDim2.new(1, -28, 1, 0); nowLbl.Position = UDim2.new(0, 14, 0, 0)
        local ctrlRow = card(p, 40)
        local function mkMusicBtn(sym, xFrac)
            local b = Instance.new("TextButton"); b.Text = sym
            b.Font = F.Bold; b.TextSize = 16; b.TextColor3 = TEXT
            b.BackgroundTransparency = 1; b.Size = UDim2.new(0.2, 0, 1, 0)
            b.Position = UDim2.new(xFrac, 0, 0, 0); b.AutoButtonColor = false; b.Parent = ctrlRow
            b.MouseEnter:Connect(function() tw(b, .1, { TextColor3 = accTextCol() }) end)
            b.MouseLeave:Connect(function() tw(b, .1, { TextColor3 = TEXT }) end)
            press(b)
            return b
        end
        mkMusicBtn("«", 0); mkMusicBtn("▶", 0.2); mkMusicBtn("⏸", 0.4); mkMusicBtn("■", 0.6); mkMusicBtn("»", 0.8)
        sec(p, "Volumen", "volume")
        mkSlider(p, "Volumen general", 0, 3, 1, nil, function(v) return string.format("%.1f", v) end)
    end

    -- ── EXTRA ──
    do local p = pages.extra
        local TeleportService = game:GetService("TeleportService")
        local addIntro = newIntro(p)
        sec(p, "Servidor", "server")

        local function pingColor(ms)
            if ms < 80 then return Color3.fromRGB(60, 200, 100)
            elseif ms < 150 then return Color3.fromRGB(220, 185, 40)
            elseif ms < 250 then return Color3.fromRGB(230, 120, 40) end
            return Color3.fromRGB(220, 60, 60)
        end
        local function fpsColor(f)
            if f >= 50 then return Color3.fromRGB(60, 200, 100)
            elseif f >= 30 then return Color3.fromRGB(220, 185, 40) end
            return Color3.fromRGB(220, 60, 60)
        end

        local srvCard = fr(p, UDim2.new(1, -20, 0, 218), nil, CARD, 0)
        corner(srvCard, 12); stk(srvCard, STR, 1)

        local avatarBox = fr(srvCard, UDim2.new(0, 70, 0, 70), UDim2.new(0, 14, 0, 14), PANEL, 0)
        corner(avatarBox, 14)
        local avatarImg = Instance.new("ImageLabel")
        avatarImg.Image = "rbxthumb://type=AvatarHeadShot&id=" .. lp.UserId .. "&w=150&h=150"
        avatarImg.BackgroundTransparency = 1; avatarImg.ScaleType = Enum.ScaleType.Crop
        avatarImg.Size = UDim2.new(1, 0, 1, 0); avatarImg.Parent = avatarBox; corner(avatarImg, 14)

        local GREEN = Color3.fromRGB(60, 200, 100)
        local ring = fr(srvCard, UDim2.new(0, 14, 0, 14), UDim2.new(0, 70, 0, 70), GREEN, 0.4)
        corner(ring, 100); ring:SetAttribute("NoFade", true)
        local dot = fr(srvCard, UDim2.new(0, 14, 0, 14), UDim2.new(0, 70, 0, 70), GREEN, 0)
        corner(dot, 100); stk(dot, CARD, 2); dot:SetAttribute("NoFade", true)
        task.spawn(function()
            while ring.Parent do
                if Motion.off then task.wait(0.5); continue end
                ring.Size = UDim2.new(0, 14, 0, 14); ring.Position = UDim2.new(0, 70, 0, 70)
                ring.BackgroundTransparency = 0.4
                tw(ring, 1.2, { Size = UDim2.new(0, 30, 0, 30), Position = UDim2.new(0, 62, 0, 62), BackgroundTransparency = 1 })
                task.wait(1.5)
            end
        end)

        local nameL = lbl(srvCard, lp.DisplayName, 16, TEXT, F.Title)
        nameL.Size = UDim2.new(1, -250, 0, 22); nameL.Position = UDim2.new(0, 98, 0, 14)
        nameL.TextTruncate = Enum.TextTruncate.AtEnd
        local userL = lbl(srvCard, "@" .. lp.Name .. " · #" .. lp.UserId, 10, SUB, F.Mono)
        userL.Size = UDim2.new(1, -250, 0, 16); userL.Position = UDim2.new(0, 98, 0, 37)
        userL.TextTruncate = Enum.TextTruncate.AtEnd
        local gameIcon = Instance.new("ImageLabel")
        gameIcon.Image = ICONS["gamepad"] or ""; gameIcon.ImageColor3 = ACC
        gameIcon.BackgroundTransparency = 1; gameIcon.ScaleType = Enum.ScaleType.Fit
        gameIcon.Size = UDim2.new(0, 14, 0, 14); gameIcon.Position = UDim2.new(0, 98, 0, 62)
        gameIcon.Parent = srvCard; regAcc(gameIcon, "ImageColor3")
        local gameLabel = lbl(srvCard, tostring(game.PlaceId), 11, TEXT, F.Med)
        gameLabel.Size = UDim2.new(1, -272, 0, 18); gameLabel.Position = UDim2.new(0, 116, 0, 60)
        gameLabel.TextTruncate = Enum.TextTruncate.AtEnd

        local pingVal = lbl(srvCard, "—", 21, TEXT, F.Mono, Enum.TextXAlignment.Right)
        pingVal.Size = UDim2.new(0, 120, 0, 28); pingVal.Position = UDim2.new(1, -134, 0, 12)
        local pingTag = lbl(srvCard, "PING", 9, SUB, F.Bold, Enum.TextXAlignment.Right)
        pingTag.Size = UDim2.new(0, 120, 0, 12); pingTag.Position = UDim2.new(1, -134, 0, 40)
        local pingBarBg = fr(srvCard, UDim2.new(0, 120, 0, 4), UDim2.new(1, -134, 0, 58), STR, 0); corner(pingBarBg, 2)
        local pingBar = fr(pingBarBg, UDim2.new(0, 0, 1, 0), nil, GREEN, 0); corner(pingBar, 2)

        fr(srvCard, UDim2.new(1, -28, 0, 1), UDim2.new(0, 14, 0, 98), STR, 0)

        local chipRow = fr(srvCard, UDim2.new(1, -28, 0, 50), UDim2.new(0, 14, 0, 108), WHITE, 1)
        local plVal  = mkChip(chipRow, 1, 4, "users",   "JUGADORES",     "—",       addIntro)
        local fpsVal = mkChip(chipRow, 2, 4, "gauge",   "FPS",           "—",       addIntro)
        local tmVal  = mkChip(chipRow, 3, 4, "clock",   "TIEMPO",        "0:00:00", addIntro)
        local exVal  = mkChip(chipRow, 4, 4, "rocket",  "EXECUTE TOTAL", "—",       addIntro)

        -- Suma 1 por esta ejecución y luego refresca cada 60 s con GET (no suma)
        task.spawn(function()
            local total = counterCall("POST", "/hit")
            if total then exVal.Text = fmtNum(total) end
            while srvCard.Parent do
                task.wait(60)
                if p.Visible and UI.Open then
                    local t = counterCall("GET", "/")
                    if t then exVal.Text = fmtNum(t) end
                end
            end
        end)

        local actRow = fr(srvCard, UDim2.new(1, -28, 0, 34), UDim2.new(0, 14, 0, 170), WHITE, 1)
        local function mkActBtn(par, txt, size, pos)
            local b = Instance.new("TextButton"); b.Text = txt; b:SetAttribute("orig", txt)
            b.Font = F.Bold; b.TextSize = 10; b.TextColor3 = TEXT
            b.BackgroundColor3 = PANEL; b.Size = size; b.Position = pos
            b.AutoButtonColor = false; b.Parent = par
            corner(b, 8); local s = stk(b, STR, 1)
            autoText(b, 10, 7)
            addIntro(b); press(b)
            b.MouseEnter:Connect(function() tw(b, .12, { BackgroundColor3 = ACC, TextColor3 = onAcc() }); tw(s, .12, { Color = ACC }) end)
            b.MouseLeave:Connect(function() tw(b, .12, { BackgroundColor3 = PANEL, TextColor3 = TEXT }); tw(s, .12, { Color = STR }) end)
            return b
        end

        local jobBox = fr(actRow, UDim2.new(0.46, -6, 1, 0), nil, PANEL, 0)
        corner(jobBox, 8); stk(jobBox, STR, 1)
        local jobId = game.JobId
        local jobTxt = lbl(jobBox, (jobId == "") and "ID: Studio (sin JobId)" or ("ID: " .. string.sub(jobId, 1, 13) .. "…"), 10, TEXT, F.Mono)
        jobTxt.Size = UDim2.new(1, -66, 1, 0); jobTxt.Position = UDim2.new(0, 10, 0, 0)
        autoText(jobTxt, 10, 7)
        local copyBtn = mkActBtn(jobBox, "COPIAR", UDim2.new(0, 52, 0, 22), UDim2.new(1, -57, 0.5, -11))
        copyBtn.MouseButton1Click:Connect(function()
            if jobId ~= "" and (setclipboard or toclipboard) then
                local ok = copyText(jobId)
                flash(copyBtn, ok and "Copiado" or "Error")
                if ok then Notify("JobId copiado", "success") end
            else
                flash(copyBtn, "Sin ID")
            end
        end)

        local rejoinBtn = mkActBtn(actRow, "REJOIN", UDim2.new(0.27, -6, 1, 0), UDim2.new(0.46, 0, 0, 0))
        local hopBtn = mkActBtn(actRow, "SERVER HOP", UDim2.new(0.27, 0, 1, 0), UDim2.new(0.73, 0, 0, 0))

        rejoinBtn.MouseButton1Click:Connect(function()
            rejoinBtn.Text = "Reconectando…"
            pcall(function()
                if #Players:GetPlayers() <= 1 then
                    lp:Kick("\nReconectando…")
                    task.wait()
                    TeleportService:Teleport(game.PlaceId, lp)
                else
                    TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, lp)
                end
            end)
            task.delay(6, function()
                if rejoinBtn.Parent and rejoinBtn.Text == "Reconectando…" then rejoinBtn.Text = rejoinBtn:GetAttribute("orig") end
            end)
        end)

        local hopping = false
        hopBtn.MouseButton1Click:Connect(function()
            if hopping then return end
            hopping = true; hopBtn.Text = "Buscando…"
            task.spawn(function()
                local url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=Asc&excludeFullGames=true&limit=100"
                local body
                local okG, res = pcall(function() return game:HttpGet(url) end)
                if okG and type(res) == "string" then body = res
                else
                    local r = httpRequest({ Url = url, Method = "GET" })
                    if r then body = r.Body end
                end
                local target
                if body then
                    local okD, data = pcall(function() return HttpService:JSONDecode(body) end)
                    if okD and type(data) == "table" and type(data.data) == "table" then
                        local list = {}
                        for _, s in ipairs(data.data) do
                            if s.id ~= game.JobId and s.playing and s.maxPlayers and s.playing < s.maxPlayers then
                                list[#list + 1] = s.id
                            end
                        end
                        if #list > 0 then target = list[math.random(1, #list)] end
                    end
                end
                if target then
                    hopBtn.Text = "Saltando…"
                    pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, target, lp) end)
                    task.wait(6)
                    if hopBtn.Parent and hopBtn.Text == "Saltando…" then hopBtn.Text = hopBtn:GetAttribute("orig") end
                else
                    flash(hopBtn, body and "Sin servidores" or "Sin acceso HTTP", 2)
                end
                hopping = false
            end)
        end)

        task.spawn(function()
            pcall(function()
                local info = game:GetService("MarketplaceService"):GetProductInfo(game.PlaceId)
                if info and info.Name then gameLabel.Text = info.Name end
            end)
        end)

        -- Actualización en vivo (cada 0.5 s) por el ticker central
        local accT, frames = 0, 0
        Ticker.add(function(dt)
            accT = accT + dt; frames = frames + 1
            if accT < 0.5 then return end
            local fps = math.floor(frames / accT + 0.5)
            accT, frames = 0, 0
            if not p.Visible then return end
            fpsVal.Text = tostring(fps); fpsVal.TextColor3 = fpsColor(fps)
            plVal.Text = #Players:GetPlayers() .. "/" .. Players.MaxPlayers
            local t = math.floor(workspace.DistributedGameTime)
            tmVal.Text = string.format("%d:%02d:%02d", math.floor(t / 3600), math.floor(t / 60) % 60, t % 60)
            pcall(function()
                local ping = math.floor(game:GetService("Stats").Network.ServerStatsItem["Data Ping"]:GetValue())
                local col = pingColor(ping)
                pingVal.Text = ping .. "ms"; pingVal.TextColor3 = col
                tw(pingBar, .4, { Size = UDim2.new(math.clamp(ping / 400, 0, 1), 0, 1, 0), BackgroundColor3 = col })
            end)
        end)

        sec(p, "Botones flotantes", "grid")
        mkToggle(p, "Mostrar botones flotantes", false, function(on) FloatOn = on; refreshFloat() end, "grid")
        do
            local FLOAT_OPTS = {
                { key = "ESP",       label = "ESP" },
                { key = "AutoShoot", label = "Auto Shoot" },
                { key = "SilentAim", label = "Silent Aim" },
                { key = "Invisible", label = "Invisible" },
            }
            FeatureCount = FeatureCount + 1
            local fsCard = card(p, 84)
            local fsLbl = lbl(fsCard, "Qué mostrar", 13, TEXT, F.Med)
            fsLbl.Size = UDim2.new(0.5, 0, 0, 28); fsLbl.Position = UDim2.new(0, 14, 0, 4)
            local fsSum = lbl(fsCard, "", 11, SUB, F.Reg, Enum.TextXAlignment.Right)
            fsSum.Size = UDim2.new(0.4, 0, 0, 28); fsSum.Position = UDim2.new(0.6, -14, 0, 4)
            local fsHold = fr(fsCard, UDim2.new(1, -24, 0, 30), UDim2.new(0, 12, 0, 40), WHITE, 1)
            local fsLay = Instance.new("UIListLayout"); fsLay.FillDirection = Enum.FillDirection.Horizontal
            fsLay.Padding = UDim.new(0, 6); fsLay.SortOrder = Enum.SortOrder.LayoutOrder; fsLay.Parent = fsHold

            local fsChips = {}
            local function fsSave()
                local t = {}
                for _, o in ipairs(FLOAT_OPTS) do t[o.key] = FloatSel[o.key] == true end
                Flags.floatSel = t; saveSettings()
            end
            local function fsPaint()
                local n, last = 0, nil
                for _, c in ipairs(fsChips) do
                    if c.key then
                        local on = FloatSel[c.key] == true
                        if on then n = n + 1; last = c.label end
                        c.b.BackgroundColor3 = on and ACC or PANEL
                        c.b.TextColor3 = on and onAcc() or TEXT
                        c.s.Color = on and ACC or STR
                    else
                        c.b.BackgroundColor3 = PANEL; c.b.TextColor3 = SUB; c.s.Color = STR
                    end
                end
                fsSum.Text = (n == 0) and "Ninguno" or (n == #FLOAT_OPTS and "Todos") or (n == 1 and last or (n .. " botones"))
            end
            local function mkFsChip(txt, order, key, onClick)
                local b = Instance.new("TextButton"); b.Text = txt; b.LayoutOrder = order
                b.Font = F.Bold; b.TextSize = 11; b.AutoButtonColor = false
                b.Size = UDim2.new(0, 0, 1, 0); b.AutomaticSize = Enum.AutomaticSize.X; b.Parent = fsHold
                corner(b, 8)
                local pd = Instance.new("UIPadding"); pd.PaddingLeft = UDim.new(0, 12); pd.PaddingRight = UDim.new(0, 12); pd.Parent = b
                local s = stk(b, STR, 1); press(b)
                b.MouseButton1Click:Connect(onClick)
                fsChips[#fsChips + 1] = { b = b, s = s, key = key, label = txt }
            end
            for k, o in ipairs(FLOAT_OPTS) do
                mkFsChip(o.label, k, o.key, function()
                    FloatSel[o.key] = not FloatSel[o.key]
                    fsSave(); fsPaint(); refreshFloat()
                end)
            end
            mkFsChip("Todos", 5, nil, function()
                for _, o in ipairs(FLOAT_OPTS) do FloatSel[o.key] = true end
                fsSave(); fsPaint(); refreshFloat()
            end)
            mkFsChip("Ninguno", 6, nil, function()
                for _, o in ipairs(FLOAT_OPTS) do FloatSel[o.key] = false end
                fsSave(); fsPaint(); refreshFloat()
            end)
            fsPaint()
            Theme.L[#Theme.L + 1] = fsPaint; Theme.AccL[#Theme.AccL + 1] = fsPaint
            SearchIndex[#SearchIndex + 1] = { f = fsCard, t = "qué mostrar botones flotantes esp auto shoot silent aim invisible", section = CurrentSection }
        end
        sec(p, "Farm", "coins")
        mkToggle(p, "Auto Farm Evento", false, nil, "coins")
        sec(p, "Spam de emote", "joystick")
        mkToggle(p, "Spam de emote", false, nil, "joystick")
        mkDropdown(p, "Emote", { "Ninguno" }, 1, nil, "joystick")
        mkButton(p, "Actualizar lista de emotes", false, function() Notify("Lista de emotes actualizada", "success") end)
    end

    -- ── SETTINGS ──
    do local p = pages.settings
        -- ── Funciones activas: lista en vivo de todo lo que está encendido, con interruptor para apagarlo ──
        sec(p, "Funciones activas", "power")
        do
            local ROW, HEAD = 36, 42
            local act = card(p, HEAD + 40)
            local title = lbl(act, "Ninguna función activa", 12, TEXT, F.Bold)
            title.Size = UDim2.new(1, -150, 0, HEAD - 8); title.Position = UDim2.new(0, 14, 0, 4)
            autoText(title, 12, 8)
            local offAll = Instance.new("TextButton"); offAll.Text = "Apagar todo"; offAll.Font = F.Bold
            offAll.TextSize = 10; offAll.TextColor3 = TEXT; offAll.BackgroundColor3 = PANEL
            offAll.AutoButtonColor = false; offAll.Size = UDim2.new(0, 104, 0, 26)
            offAll.Position = UDim2.new(1, -118, 0, 8); offAll.Parent = act; corner(offAll, 8)
            local offS = stk(offAll, STR, 1); autoText(offAll, 10, 7); press(offAll)
            offAll.MouseEnter:Connect(function() tw(offS, .1, { Color = ACC }) end)
            offAll.MouseLeave:Connect(function() tw(offS, .1, { Color = STR }) end)
            fr(act, UDim2.new(1, -28, 0, 1), UDim2.new(0, 14, 0, HEAD - 1), STR, 0)
            local emptyL = lbl(act, "Activa una función y aparecerá aquí para apagarla desde este panel.", 11, SUB, F.Reg)
            emptyL.Size = UDim2.new(1, -28, 0, 34); emptyL.Position = UDim2.new(0, 14, 0, HEAD + 2)
            autoText(emptyL, 11, 8)
            local list = fr(act, UDim2.new(1, -20, 0, 0), UDim2.new(0, 10, 0, HEAD + 6), WHITE, 1)
            local ll = Instance.new("UIListLayout"); ll.SortOrder = Enum.SortOrder.LayoutOrder
            ll.Padding = UDim.new(0, 4); ll.Parent = list

            local tabLabel = {}
            for _, t in ipairs(CFG.Tabs) do tabLabel[t.id] = t.label end
            local function collect()
                local out = {}
                for key, ctl in pairs(Controls) do
                    if not string.find(key, "^settings:") then
                        local ok, v = pcall(ctl.Get)
                        if ok and v == true then out[#out + 1] = key end
                    end
                end
                table.sort(out)
                return out
            end
            local rowsF, sig = {}, "\0"
            local function rebuild(keys)
                for _, r in ipairs(rowsF) do r:Destroy() end
                rowsF = {}
                for k, key in ipairs(keys) do
                    local tid, nm = string.match(key, "^([^:]+):(.+)$")
                    nm = string.gsub(nm or key, "#%d+$", "")
                    local row = fr(list, UDim2.new(1, 0, 0, ROW - 4), nil, PANEL, 0)
                    row.LayoutOrder = k; corner(row, 8); rowsF[#rowsF + 1] = row
                    local dot = fr(row, UDim2.new(0, 8, 0, 8), UDim2.new(0, 12, 0.5, -4), ACC, 0)
                    corner(dot, 4); regAcc(dot, "BackgroundColor3")
                    local nl = lbl(row, nm, 12, TEXT, F.Med)
                    nl.Size = UDim2.new(1, -190, 1, -6); nl.Position = UDim2.new(0, 28, 0, 3); autoText(nl, 12, 8)
                    local tg = lbl(row, tabLabel[tid] or tid or "", 10, SUB, F.Bold, Enum.TextXAlignment.Right)
                    tg.Size = UDim2.new(0, 90, 1, 0); tg.Position = UDim2.new(1, -146, 0, 0); autoText(tg, 10, 7)
                    local sw = Instance.new("TextButton"); sw.Text = ""; sw.AutoButtonColor = false
                    sw.BackgroundColor3 = ACC; regAcc(sw, "BackgroundColor3")
                    sw.Size = UDim2.new(0, 40, 0, 20); sw.Position = UDim2.new(1, -52, 0.5, -10); sw.Parent = row
                    corner(sw, 10)
                    local kn = fr(sw, UDim2.new(0, 16, 0, 16), UDim2.new(1, -18, 0.5, -8), WHITE, 0); corner(kn, 8)
                    sw.MouseButton1Click:Connect(function()
                        local ctl = Controls[key]
                        if ctl then ctl.Set(false) end
                        tw(kn, .15, { Position = UDim2.new(0, 2, 0.5, -8) })
                        tw(sw, .15, { BackgroundColor3 = STR })
                    end)
                end
                local n = #keys
                title.Text = (n == 0) and "Ninguna función activa" or (n .. (n == 1 and " función activa" or " funciones activas"))
                emptyL.Visible = (n == 0); offAll.Visible = (n > 0)
                local h = HEAD + (n == 0 and 40 or (n * ROW + 8))
                local X = act.Size.X
                tw(act, .2, { Size = UDim2.new(X.Scale, X.Offset, 0, h) }, QUINT)
            end
            offAll.MouseButton1Click:Connect(function()
                for _, key in ipairs(collect()) do
                    local ctl = Controls[key]; if ctl then ctl.Set(false) end
                end
            end)
            local acc = 0
            local function refresh(force)
                local keys = collect()
                local sg = table.concat(keys, "|")
                if force or sg ~= sig then sig = sg; rebuild(keys) end
            end
            Ticker.add(function(dt)
                acc = acc + dt
                if acc < 0.25 then return end
                acc = 0
                if p.Visible and UI.Open and not UI.Collapsed then refresh(false) end
            end)
            p:GetPropertyChangedSignal("Visible"):Connect(function() if p.Visible then refresh(false) end end)
            refresh(true)
        end

        sec(p, "Tema", "palette")
        local thRow = card(p, 78)
        local thLabel = lbl(thRow, "Modo de la interfaz", 10, SUB, F.Bold)
        thLabel.Size = UDim2.new(1, -28, 0, 16); thLabel.Position = UDim2.new(0, 14, 0, 7)
        local thHold = fr(thRow, UDim2.new(1, -24, 0, 38), UDim2.new(0, 12, 0, 30), WHITE, 1)
        local thLay = Instance.new("UIListLayout"); thLay.FillDirection = Enum.FillDirection.Horizontal
        thLay.Padding = UDim.new(0, 8); thLay.SortOrder = Enum.SortOrder.LayoutOrder; thLay.Parent = thHold
        local THEME_OPTS = {
            { id = "Blanco",      label = "Blanco" },
            { id = "Negro",       label = "Negro" },
            { id = "LiquidGlass", label = "Glass" },
        }
        local thBtns = {}
        for k, o in ipairs(THEME_OPTS) do
            local tb = Instance.new("TextButton"); tb.Text = o.label; tb.Font = F.Bold
            tb.TextSize = 11; tb.AutoButtonColor = false; tb.LayoutOrder = k
            tb.Size = UDim2.new(1 / 3, -6, 1, 0); tb.BackgroundTransparency = 0; tb.TextTransparency = 0
            tb.Parent = thHold; corner(tb, 9)
            local pd = Instance.new("UIPadding"); pd.PaddingLeft = UDim.new(0, 26); pd.PaddingRight = UDim.new(0, 8); pd.Parent = tb
            autoText(tb, 11, 8, Enum.TextXAlignment.Left)
            -- muestra del color del tema (desplazada 1 en R para que el remapeo de colores no la toque)
            local d = Defs[o.id].BG
            local dot = fr(tb, UDim2.new(0, 14, 0, 14), UDim2.new(0, -19, 0.5, -7),
                Color3.fromRGB(math.min(255, math.floor(d.R * 255 + .5) + 1), math.floor(d.G * 255 + .5), math.floor(d.B * 255 + .5)), 0)
            corner(dot, 7); stk(dot, WHITE, 1).Transparency = 0.4
            thBtns[o.id] = { b = tb, s = stk(tb, STR, 1) }
            press(tb)
            tb.MouseButton1Click:Connect(function() Theme.set(o.id) end)
        end
        local function refreshTheme()
            for id, t in pairs(thBtns) do
                local on = (Theme.Name == id)
                t.b.BackgroundColor3 = on and ACC or PANEL
                t.b.TextColor3       = on and onAcc() or TEXT
                t.b.BackgroundTransparency = 0
                t.s.Color            = on and ACC or STR
            end
        end
        refreshTheme()
        Theme.L[#Theme.L + 1] = refreshTheme; Theme.AccL[#Theme.AccL + 1] = refreshTheme

        sec(p, "Rendimiento", "zap")
        mkToggle(p, "Reducir animaciones", false, function(on) Motion.set(on) end, "zap")

        sec(p, "Imagen de fondo", "image")
        local curAlpha = CFG.BgAlpha
        mkSlider(p, "Transparencia BG", 0, 100, math.floor(CFG.BgAlpha * 100), function(v)
            curAlpha = v / 100
            if bgImg then bgImg.ImageTransparency = curAlpha end
        end)
        mkToggle(p, "Mostrar imagen", true, function(on) if bgImg then bgImg.Visible = on end end, "image")

        local bgSlots = {}
        for _, b in ipairs(CFG.Backgrounds) do
            if b.id and b.id ~= "" then bgSlots[#bgSlots + 1] = b end
        end
        local THW, THH, GAP, PER = 84, 52, 8, 6
        local rowsN = math.max(1, math.ceil(#bgSlots / PER))
        local bgRow = card(p, 32 + rowsN * (THH + GAP))
        local bgLabel = lbl(bgRow, "Fondo", 10, SUB, F.Bold)
        bgLabel.Size = UDim2.new(1, 0, 0, 18); bgLabel.Position = UDim2.new(0, 14, 0, 5)
        local curBgId = pickBg().id
        local bgToken = 0
        local function setBg(id)
            if not bgImg then return end
            bgToken = bgToken + 1; local my = bgToken
            task.spawn(function()
                tw(bgImg, .18, { ImageTransparency = 1 }); task.wait(.18)
                if my ~= bgToken then return end
                bgImg.Image = bgUrl(id)
                local t0 = os.clock()
                while not bgImg.IsLoaded and os.clock() - t0 < 1.5 do task.wait() end
                if my ~= bgToken then return end
                tw(bgImg, .35, { ImageTransparency = curAlpha })
            end)
        end
        local thumbs = {}
        local function refreshThumbs()
            for _, t in ipairs(thumbs) do
                local on = (t.id == curBgId)
                t.s.Color = on and ACC or STR; t.s.Thickness = on and 2.5 or 1
            end
        end
        for k, b in ipairs(bgSlots) do
            local col, row = (k - 1) % PER, math.floor((k - 1) / PER)
            local tb = Instance.new("ImageButton"); tb.Image = bgUrl(b.id)
            tb.ScaleType = Enum.ScaleType.Crop; tb.BackgroundColor3 = PANEL
            tb.AutoButtonColor = false; tb.Size = UDim2.new(0, THW, 0, THH)
            tb.Position = UDim2.new(0, 12 + col * (THW + GAP), 0, 26 + row * (THH + GAP)); tb.Parent = bgRow
            corner(tb, 8)
            local ts = stk(tb, STR, 1)
            local nl = lbl(tb, b.name, 9, WHITE, F.Bold, Enum.TextXAlignment.Center)
            nl.Size = UDim2.new(1, 0, 0, 15); nl.Position = UDim2.new(0, 0, 1, -15); nl.BackgroundTransparency = 0.4
            nl.BackgroundColor3 = Color3.new(0, 0, 0); nl.ZIndex = 2
            local warnL = lbl(tb, "⚠", 22, Color3.fromRGB(235, 170, 40), F.Bold, Enum.TextXAlignment.Center)
            warnL.Size = UDim2.new(1, 0, 1, -15); warnL.ZIndex = 2; warnL.Visible = false
            task.spawn(function()
                pcall(function()
                    game:GetService("ContentProvider"):PreloadAsync({ tb }, function(_, status)
                        if status == Enum.AssetFetchStatus.Failure or status == Enum.AssetFetchStatus.TimedOut then
                            warnL.Visible = true
                        end
                    end)
                end)
                local t0 = os.clock()
                while not tb.IsLoaded and os.clock() - t0 < 8 do task.wait(.25) end
                warnL.Visible = not tb.IsLoaded
            end)
            thumbs[#thumbs + 1] = { id = b.id, s = ts }
            tb.MouseEnter:Connect(function() tw(tb, .1, { ImageTransparency = 0.12 }) end)
            tb.MouseLeave:Connect(function() tw(tb, .1, { ImageTransparency = 0 }) end)
            tb.MouseButton1Click:Connect(function()
                if curBgId == b.id then return end
                curBgId = b.id; setBg(b.id); refreshThumbs()
                Store.BgId = b.id; saveSettings()
            end)
        end
        refreshThumbs(); Theme.AccL[#Theme.AccL + 1] = refreshThumbs

        sec(p, "Color de acento", "paintbrush")
        local colRow = card(p, 56)
        local colLabel = lbl(colRow, "Preset", 10, SUB, F.Bold)
        colLabel.Size = UDim2.new(1, 0, 0, 18); colLabel.Position = UDim2.new(0, 14, 0, 5)
        local accentPresets = {
            Color3.fromRGB(90, 120, 255), Color3.fromRGB(160, 80, 255), Color3.fromRGB(60, 190, 120),
            Color3.fromRGB(220, 80, 80),  Color3.fromRGB(220, 150, 40), Color3.fromRGB(240, 80, 170),
            Color3.fromRGB(40, 200, 220), Color3.fromRGB(150, 215, 60), Color3.fromRGB(255, 255, 255),
        }
        local swatches = {}
        local function refreshSwatches()
            for _, s in ipairs(swatches) do
                local on = colKey(s.c) == colKey(ACC)
                s.st.Color = on and TEXT or STR; s.st.Thickness = on and 2.5 or 1
            end
        end
        for k, c in ipairs(accentPresets) do
            local sw = fr(colRow, UDim2.new(0, 28, 0, 24), UDim2.new(0, 12 + (k - 1) * 36, 0, 26), c, 0)
            corner(sw, 7)
            local st = stk(sw, STR, 1)
            swatches[k] = { c = c, st = st, sw = sw }
            local ob = Instance.new("TextButton"); ob.Text = ""; ob.BackgroundTransparency = 1
            ob.Size = UDim2.new(1, 0, 1, 0); ob.Parent = sw
            ob.MouseButton1Click:Connect(function() setAccent(c) end)
            ob.MouseEnter:Connect(function()
                tw(sw, .1, { Size = UDim2.new(0, 28, 0, 28), Position = UDim2.new(0, 12 + (k - 1) * 36, 0, 24) })
            end)
            ob.MouseLeave:Connect(function()
                tw(sw, .1, { Size = UDim2.new(0, 28, 0, 24), Position = UDim2.new(0, 12 + (k - 1) * 36, 0, 26) })
            end)
        end
        refreshSwatches(); Theme.AccL[#Theme.AccL + 1] = refreshSwatches; Theme.L[#Theme.L + 1] = refreshSwatches
        -- Paleta de colores: matiz (horizontal) × claridad (vertical), con HEX y restablecer
        FeatureCount = FeatureCount + 1
        local palCard = card(p, 132)
        local palLabel = lbl(palCard, "Paleta de colores", 10, SUB, F.Bold)
        palLabel.Size = UDim2.new(1, 0, 0, 18); palLabel.Position = UDim2.new(0, 14, 0, 5)
        local PAL_TOP, PAL_H = 26, 96
        local palHold = fr(palCard, UDim2.new(1, -144, 0, PAL_H), UDim2.new(0, 14, 0, PAL_TOP), WHITE, 1)
        corner(palHold, 8); stk(palHold, STR, 1)
        -- capa 1: arcoíris (matiz)
        local palBase = fr(palHold, UDim2.new(1, 0, 1, 0), nil, WHITE, 0); corner(palBase, 8)
        local rbKeys = {}
        for k = 0, 6 do rbKeys[#rbKeys + 1] = ColorSequenceKeypoint.new(k / 6, Color3.fromHSV(k / 6, 1, 1)) end
        local rbGrad = Instance.new("UIGradient"); rbGrad.Color = ColorSequence.new(rbKeys); rbGrad.Parent = palBase
        -- capa 2: blanco arriba (pasteles) → transparente al centro → negro abajo (oscuros)
        local palShade = fr(palHold, UDim2.new(1, 0, 1, 0), nil, WHITE, 0); corner(palShade, 8)
        local shGrad = Instance.new("UIGradient"); shGrad.Rotation = 90
        shGrad.Color = ColorSequence.new({
            ColorSequenceKeypoint.new(0, WHITE), ColorSequenceKeypoint.new(0.49, WHITE),
            ColorSequenceKeypoint.new(0.51, Color3.new(0, 0, 0)), ColorSequenceKeypoint.new(1, Color3.new(0, 0, 0)) })
        shGrad.Transparency = NumberSequence.new({
            NumberSequenceKeypoint.new(0, 0.15), NumberSequenceKeypoint.new(0.5, 1), NumberSequenceKeypoint.new(1, 0.4) })
        shGrad.Parent = palShade
        -- marcador
        local palMark = fr(palHold, UDim2.new(0, 18, 0, 18), UDim2.new(0, 0, 0, 0), WHITE, 0)
        palMark.AnchorPoint = Vector2.new(0.5, 0.5); corner(palMark, 9)
        local palMarkSt = stk(palMark, Color3.new(0, 0, 0), 1); palMarkSt.Transparency = 0.5
        local palDot = fr(palMark, UDim2.new(0, 12, 0, 12), UDim2.new(0.5, 0, 0.5, 0), ACC, 0)
        palDot.AnchorPoint = Vector2.new(0.5, 0.5); corner(palDot, 6); regAcc(palDot, "BackgroundColor3")
        local palHit = Instance.new("TextButton"); palHit.Text = ""; palHit.BackgroundTransparency = 1
        palHit.Size = UDim2.new(1, 0, 1, 0); palHit.Parent = palHold

        -- panel derecho: vista previa, HEX y restablecer
        local palPrev = fr(palCard, UDim2.new(0, 104, 0, 38), UDim2.new(1, -118, 0, PAL_TOP), ACC, 0)
        corner(palPrev, 8); stk(palPrev, STR, 1); regAcc(palPrev, "BackgroundColor3")
        local hexBox = Instance.new("TextBox"); hexBox.Font = F.Mono; hexBox.TextSize = 12
        hexBox.TextColor3 = TEXT; hexBox.PlaceholderText = "#RRGGBB"; hexBox.PlaceholderColor3 = SUB
        hexBox.ClearTextOnFocus = false; hexBox.BackgroundColor3 = PANEL; hexBox.Text = ""
        hexBox.TextXAlignment = Enum.TextXAlignment.Center
        hexBox.Size = UDim2.new(0, 104, 0, 26); hexBox.Position = UDim2.new(1, -118, 0, PAL_TOP + 44)
        hexBox.Parent = palCard; corner(hexBox, 7)
        local hexSt = stk(hexBox, STR, 1)
        hexBox.Focused:Connect(function() tw(hexSt, .1, { Color = ACC }) end)
        local palReset = Instance.new("TextButton"); palReset.Text = "Restablecer"; palReset.Font = F.Bold
        palReset.TextSize = 10; palReset.TextColor3 = TEXT; palReset.BackgroundColor3 = PANEL
        palReset.AutoButtonColor = false; palReset.Size = UDim2.new(0, 104, 0, 22)
        palReset.Position = UDim2.new(1, -118, 0, PAL_TOP + 76); palReset.Parent = palCard
        corner(palReset, 7); local palResetSt = stk(palReset, STR, 1); press(palReset)
        palReset.MouseEnter:Connect(function() tw(palResetSt, .1, { Color = ACC }) end)
        palReset.MouseLeave:Connect(function() tw(palResetSt, .1, { Color = STR }) end)

        -- color en la posición (fx, fy) de la paleta (misma fórmula que los degradados)
        local function palColor(fx, fy)
            local base = Color3.fromHSV(math.clamp(fx, 0, 1), 1, 1)
            if fy < 0.5 then return base:Lerp(WHITE, 0.85 * (0.5 - fy) / 0.5) end
            return base:Lerp(Color3.new(0, 0, 0), 0.6 * (fy - 0.5) / 0.5)
        end
        -- posición más cercana a un color cualquiera (presets, HEX…)
        local function palFind(col)
            local h, sat = col:ToHSV()
            local bestFy, bestD = 0.5, math.huge
            for j = 0, 50 do
                local fy = j / 50
                local c = palColor(h, fy)
                local d = (c.R - col.R) ^ 2 + (c.G - col.G) ^ 2 + (c.B - col.B) ^ 2
                if d < bestD then bestD = d; bestFy = fy end
            end
            return h, bestFy, sat
        end
        local function hexOf(c)
            return string.format("#%02X%02X%02X", math.floor(c.R * 255 + .5), math.floor(c.G * 255 + .5), math.floor(c.B * 255 + .5))
        end
        local function parseHex(s)
            s = string.gsub(s, "[#%s]", "")
            if #s == 3 then
                s = string.rep(string.sub(s, 1, 1), 2) .. string.rep(string.sub(s, 2, 2), 2) .. string.rep(string.sub(s, 3, 3), 2)
            end
            if #s ~= 6 or not string.match(s, "^%x+$") then return nil end
            return Color3.fromRGB(tonumber(string.sub(s, 1, 2), 16), tonumber(string.sub(s, 3, 4), 16), tonumber(string.sub(s, 5, 6), 16))
        end

        local palDrag = false
        local function palSync()
            if not hexBox:IsFocused() then hexBox.Text = hexOf(ACC) end
            if not palDrag then
                local fx, fy, sat = palFind(ACC)
                palMark.Position = UDim2.new(fx, 0, fy, 0)
                palMark.Visible = sat >= 0.08   -- blanco/grises no están en la paleta: sin marcador
            end
        end
        palSync()
        Theme.AccL[#Theme.AccL + 1] = palSync
        Theme.L[#Theme.L + 1] = function() hexBox.PlaceholderColor3 = SUB end

        local function palPick(x, y)
            local ap, as = palHold.AbsolutePosition, palHold.AbsoluteSize
            if as.X <= 0 or as.Y <= 0 then return end
            local fx = math.clamp((x - ap.X) / as.X, 0, 1)
            local fy = math.clamp((y - ap.Y) / as.Y, 0, 1)
            palMark.Position = UDim2.new(fx, 0, fy, 0)
            setAccent(palColor(fx, fy))
        end
        palHit.InputBegan:Connect(function(i)
            if isPress(i) then palDrag = true; Sliding = palPick; palPick(i.Position.X, i.Position.Y) end
        end)
        Input.Ended[#Input.Ended + 1] = function(i)
            if palDrag and isPress(i) then palDrag = false end
        end
        hexBox.FocusLost:Connect(function()
            tw(hexSt, .1, { Color = STR })
            local c = parseHex(hexBox.Text)
            if c then setAccent(c) else hexBox.Text = hexOf(ACC) end
        end)
        palReset.MouseButton1Click:Connect(function() setAccent(CFG.Accent) end)
        SearchIndex[#SearchIndex + 1] = { f = palCard, t = "paleta de colores color acento hex personalizado", section = CurrentSection }

        sec(p, "Interfaz", "monitor")
        local scaleVals = { 0.85, 1, 1.15, 1.3 }
        mkDropdown(p, "Escala de la UI", { "Pequeña 85%", "Normal 100%", "Grande 115%", "Muy grande 130%" }, 2, function(i)
            UI.UserScale = scaleVals[i] or 1
            if UI.UpdScale then UI.UpdScale() end
        end, "monitor")

        sec(p, "Keybind", "keyboard")
        local kbCard = card(p, 44)
        local kbLbl = lbl(kbCard, "Abrir / cerrar la UI", 13, TEXT, F.Med)
        kbLbl.Size = UDim2.new(0.4, 0, 1, -8); kbLbl.Position = UDim2.new(0, 14, 0, 4)
        autoText(kbLbl, 13, 9)
        local kbBtn = Instance.new("TextButton"); kbBtn.Text = UI.Key.Name
        kbBtn.Font = F.Mono; kbBtn.TextSize = 12; kbBtn.TextColor3 = TEXT
        kbBtn.BackgroundColor3 = PANEL; kbBtn.AutoButtonColor = false
        kbBtn.Size = UDim2.new(0, 190, 0, 28); kbBtn.Position = UDim2.new(1, -204, 0.5, -14); kbBtn.Parent = kbCard
        do local pd = Instance.new("UIPadding"); pd.PaddingLeft = UDim.new(0, 8); pd.PaddingRight = UDim.new(0, 8); pd.Parent = kbBtn end
        autoText(kbBtn, 12, 8, Enum.TextXAlignment.Center)
        corner(kbBtn, 7); local kbS = stk(kbBtn, STR, 1); press(kbBtn)
        kbBtn.MouseEnter:Connect(function() tw(kbS, .1, { Color = ACC }) end)
        kbBtn.MouseLeave:Connect(function() if not UI.Rebinding then tw(kbS, .1, { Color = STR }) end end)
        local function kbDone() kbBtn.Text = UI.Key.Name; tw(kbS, .1, { Color = STR }) end
        kbBtn.MouseButton1Click:Connect(function()
            if UI.Rebinding then UI.Rebinding = nil; kbDone(); return end
            kbBtn.Text = "Presiona una tecla…"; tw(kbS, .1, { Color = ACC })
            UI.Rebinding = kbDone
        end)

        sec(p, "Sistema", "cpu")
        mkToggle(p, "Check por equipo", true, nil, "users")
        mkButton(p, "Borrar ajustes guardados", false, function()
            if delfile and isfile and isfile(SAVE_FILE) then
                pcall(delfile, SAVE_FILE); saveToken = saveToken + 1
                Notify("Ajustes borrados. Se aplicarán al reejecutar", "warning")
            else
                Notify("No hay ajustes guardados", "warning")
            end
        end)
        mkButton(p, "Descargar UI (cerrar todo)", false, function() unload() end)
    end

    -- ── CREDITS ──
    do local p = pages.credits
        local CR = CFG.Credits

        -- ── Tarjeta del autor ──
        do
            local addIntro = newIntro(p)
            local aw = fr(p, UDim2.new(1, -20, 0, 290 + 40), nil, CARD, 0)
            corner(aw, 12); stk(aw, STR, 1)
            aw.ClipsDescendants = true

            -- Banner por capas: color base → foto del avatar → aurora → degradado hacia la tarjeta → brillo
            local BN_H = 84 + 40   -- banner más alto: se ve la imagen completa y no recortada
            local banner = fr(aw, UDim2.new(1, 0, 0, BN_H), nil, ACC, 0)
            banner.ClipsDescendants = true

            -- Foto: BannerId → busto del UserId → PfpAsset. Fija (sin zoom).
            local BUST_FACE_Y = 110   -- hipótesis: centro de la cara en el busto de 420 px; ajustar si la cara queda cortada
            local photoSrc, photoBust = CFG.PfpAsset, false
            local bannerId = (CR.BannerId and CR.BannerId ~= "") and CR.BannerId or CR.BannerAsset
            if bannerId and bannerId ~= "" then
                photoSrc = imgSrc(bannerId)
            elseif tonumber(CR.UserId) then
                photoSrc = "rbxthumb://type=AvatarBust&id=" .. tostring(tonumber(CR.UserId)) .. "&w=420&h=420"
                photoBust = true
            end
            local photo = Instance.new("ImageLabel")
            photo.Image = photoSrc; photo.BackgroundTransparency = 1; photo.ScaleType = Enum.ScaleType.Crop
            photo.AnchorPoint = Vector2.new(0.5, 0.5); photo.Position = UDim2.new(0.5, 0, 0.5, 0)
            photo.Size = UDim2.new(1, 0, 1, 0); photo.Visible = false; photo.Parent = banner
            if photoBust then
                photo.ImageRectOffset = Vector2.new(0, BUST_FACE_Y - 75); photo.ImageRectSize = Vector2.new(420, 150)
            end

            -- Aurora: tres manchas de luz (círculos concéntricos) a la deriva sobre fondo oscuro
            local aurora = fr(banner, UDim2.new(1, 0, 1, 0), nil, Color3.fromRGB(12, 14, 28), 0)
            aurora.Visible = false
            local blobDefs = {
                { x = 0.10, y = 0.60, s = 170, mix = nil,                          dx = 46,  t = 5.5 },
                { x = 0.50, y = 0.85, s = 210, mix = Color3.fromRGB(160, 90, 255), dx = -54, t = 7.0 },
                { x = 0.88, y = 0.45, s = 150, mix = Color3.fromRGB(70, 220, 255), dx = -36, t = 4.8 },
            }
            local blobCircles = {}
            for _, b in ipairs(blobDefs) do
                local holder = fr(aurora, UDim2.new(0, b.s, 0, b.s), UDim2.new(b.x, -b.s / 2, b.y, -b.s / 2), WHITE, 1)
                holder:SetAttribute("NoFade", true)
                for j, scl in ipairs({ 1, 0.7, 0.42 }) do
                    local c = fr(holder, UDim2.new(scl, 0, scl, 0), UDim2.new(0.5, 0, 0.5, 0), ACC, ({ 0.9, 0.78, 0.6 })[j])
                    c.AnchorPoint = Vector2.new(0.5, 0.5); corner(c, 999)
                    blobCircles[#blobCircles + 1] = { f = c, mix = b.mix }
                end
                Motion.loop(holder, TweenInfo.new(b.t, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
                    { Position = UDim2.new(b.x, -b.s / 2 + b.dx, b.y - 0.35, -b.s / 2) })
            end
            local function paintBlobs()
                for _, e in ipairs(blobCircles) do
                    e.f.BackgroundColor3 = e.mix and ACC:Lerp(e.mix, 0.55) or ACC
                end
            end
            paintBlobs()
            Theme.AccL[#Theme.AccL + 1] = paintBlobs

            -- Degradado inferior: funde el banner con la tarjeta
            local fadeB = fr(banner, UDim2.new(1, 0, 0.32, 0), UDim2.new(0, 0, 0.68, 0), CARD, 0)
            local fadeG = Instance.new("UIGradient"); fadeG.Rotation = 90
            fadeG.Transparency = NumberSequence.new({ NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(1, 0.3) })
            fadeG.Parent = fadeB

            -- Brillo diagonal que cruza el banner cada pocos segundos
            local SHINE_Y = -0.45
            local shine = fr(banner, UDim2.new(0, 64, 1.9, 0), UDim2.new(-0.2, 0, SHINE_Y, 0), WHITE, 0)
            shine.Rotation = 18; shine:SetAttribute("NoFade", true)
            local shG = Instance.new("UIGradient")
            shG.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 1), NumberSequenceKeypoint.new(0.5, 0.82), NumberSequenceKeypoint.new(1, 1) })
            shG.Parent = shine
            local function shinePass(secs)
                shine.Position = UDim2.new(-0.2, 0, SHINE_Y, 0)
                tw(shine, secs, { Position = UDim2.new(1.15, 0, SHINE_Y, 0) }, Enum.EasingStyle.Sine)
            end
            task.spawn(function()
                while shine.Parent do
                    if Motion.off then
                        task.wait(0.5)
                    else
                        shinePass(1.5)
                        task.wait(4.5)
                    end
                end
            end)

            local AV = 84
            local glow = fr(aw, UDim2.new(0, AV, 0, AV), UDim2.new(0, 16, 0, 24 + 40), ACC, 0.55)
            corner(glow, AV); glow:SetAttribute("NoFade", true)
            task.spawn(function()
                while glow.Parent do
                    if Motion.off then task.wait(0.5); continue end
                    glow.Size = UDim2.new(0, AV, 0, AV); glow.Position = UDim2.new(0, 16, 0, 24 + 40)
                    glow.BackgroundTransparency = 0.55
                    tw(glow, 1.4, { Size = UDim2.new(0, AV + 24, 0, AV + 24), Position = UDim2.new(0, 4, 0, 12 + 40), BackgroundTransparency = 1 })
                    task.wait(1.8)
                end
            end)
            local pfpCircle = fr(aw, UDim2.new(0, AV, 0, AV), UDim2.new(0, 16, 0, 24 + 40), CARD, 0)
            corner(pfpCircle, AV)
            local pfpStroke = stk(pfpCircle, ACC, 3)
            local sweep = Instance.new("UIGradient")
            sweep.Transparency = NumberSequence.new({
                NumberSequenceKeypoint.new(0, 0), NumberSequenceKeypoint.new(0.45, 0.85),
                NumberSequenceKeypoint.new(0.55, 0.85), NumberSequenceKeypoint.new(1, 0) })
            sweep.Parent = pfpStroke
            Motion.loop(sweep, TweenInfo.new(3, Enum.EasingStyle.Linear, Enum.EasingDirection.InOut, -1), { Rotation = 360 })
            local pfpImg = Instance.new("ImageLabel")
            pfpImg.Image = (CR.AvatarId and CR.AvatarId ~= "") and imgSrc(CR.AvatarId) or CFG.PfpAsset
            pfpImg.BackgroundTransparency = 1; pfpImg.Size = UDim2.new(1, -8, 1, -8)
            pfpImg.Position = UDim2.new(0, 4, 0, 4); pfpImg.ScaleType = Enum.ScaleType.Crop
            pfpImg.Parent = pfpCircle; corner(pfpImg, AV)
            addIntro(pfpCircle)

            local nm = lbl(aw, CR.Name, 22, WHITE, F.Title)
            nm.Size = UDim2.new(1, -190, 0, 28); nm.Position = UDim2.new(0, 116, 0, 80 + 40)
            nm.TextTruncate = Enum.TextTruncate.AtEnd
            local shim = Instance.new("UIGradient"); shim.Parent = nm
            local function shimSeq()
                return ColorSequence.new({
                    ColorSequenceKeypoint.new(0, TEXT), ColorSequenceKeypoint.new(0.42, TEXT),
                    ColorSequenceKeypoint.new(0.5, accTextCol()),
                    ColorSequenceKeypoint.new(0.58, TEXT), ColorSequenceKeypoint.new(1, TEXT) })
            end
            shim.Color = shimSeq()
            task.spawn(function()
                while nm.Parent do
                    if Motion.off then task.wait(0.5); continue end
                    shim.Color = shimSeq(); shim.Offset = Vector2.new(-1, 0)
                    local t = TweenService:Create(shim, TweenInfo.new(1.6, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut), { Offset = Vector2.new(1, 0) })
                    t:Play(); t.Completed:Wait()
                    task.wait(2.4)
                end
            end)
            local acLine = fr(aw, UDim2.new(0, 42, 0, 3), UDim2.new(0, 116, 0, 110 + 40), WHITE, 0)
            corner(acLine, 2)
            local alg = Instance.new("UIGradient"); alg.Parent = acLine; regGrad(alg)
            local rl = lbl(aw, CR.Role .. " · UI3R v" .. CFG.Version, 11, SUB, F.Med)
            rl.Size = UDim2.new(1, -190, 0, 16); rl.Position = UDim2.new(0, 116, 0, 116 + 40)
            local vBadge = fr(aw, UDim2.new(0, 58, 0, 22), UDim2.new(1, -72, 0, 84 + 40), ACC, 0.85)
            corner(vBadge, 7); regAcc(vBadge, "BackgroundColor3")
            local vL = lbl(vBadge, "v" .. CFG.Version, 10, ACC, F.Bold, Enum.TextXAlignment.Center)
            vL.Size = UDim2.new(1, 0, 1, 0); regAcc(vL, "TextColor3")

            local openBtn = Instance.new("TextButton"); openBtn.Text = "Abrir enlace"; openBtn:SetAttribute("orig", openBtn.Text)
            openBtn.Font = F.Bold; openBtn.TextSize = 11; openBtn.TextColor3 = onAcc()
            openBtn.BackgroundColor3 = ACC; regAcc(openBtn, "BackgroundColor3"); regOn(openBtn, "TextColor3")
            openBtn.Size = UDim2.new(0, 126, 0, 28); openBtn.Position = UDim2.new(1, -140, 0, 16)
            openBtn.AutoButtonColor = false; openBtn.Parent = aw; corner(openBtn, 8)
            addIntro(openBtn); press(openBtn)
            openBtn.MouseEnter:Connect(function() tw(openBtn, .1, { BackgroundTransparency = 0.15 }) end)
            openBtn.MouseLeave:Connect(function() tw(openBtn, .1, { BackgroundTransparency = 0 }) end)
            openBtn.MouseButton1Click:Connect(function()
                local url = normUrl(CR.Link) or normUrl(CFG.DiscordInvite)
                local opened, copied = openLink(url)
                flash(openBtn, opened and "Abierto" or (copied and "Enlace copiado" or "Sin acceso"))
            end)

            local cpBtn = Instance.new("TextButton"); cpBtn.Text = "Copiar nombre"; cpBtn:SetAttribute("orig", cpBtn.Text)
            cpBtn.Font = F.Bold; cpBtn.TextSize = 11; cpBtn.TextColor3 = TEXT
            cpBtn.BackgroundColor3 = PANEL; cpBtn.AutoButtonColor = false
            cpBtn.Size = UDim2.new(0, 108, 0, 28); cpBtn.Position = UDim2.new(1, -256, 0, 16)
            cpBtn.Parent = aw; corner(cpBtn, 8)
            local cpSt = stk(cpBtn, STR, 1)
            addIntro(cpBtn); press(cpBtn)
            cpBtn.MouseEnter:Connect(function() tw(cpBtn, .1, { BackgroundColor3 = STR }); tw(cpSt, .1, { Color = ACC }) end)
            cpBtn.MouseLeave:Connect(function() tw(cpBtn, .1, { BackgroundColor3 = PANEL }); tw(cpSt, .1, { Color = STR }) end)
            cpBtn.MouseButton1Click:Connect(function()
                flash(cpBtn, copyText(CR.Name) and "Copiado" or "Sin acceso")
            end)

            if CR.Bio and CR.Bio ~= "" then
                local bio = lbl(aw, CR.Bio, 11, SUB, F.Reg)
                bio.Size = UDim2.new(1, -32, 0, 28); bio.Position = UDim2.new(0, 16, 0, 140 + 40)
                bio.TextWrapped = true; bio.TextYAlignment = Enum.TextYAlignment.Top
            end

            local function mkRow(y)
                local row = fr(aw, UDim2.new(1, -32, 0, 24), UDim2.new(0, 16, 0, y), WHITE, 1)
                local ll = Instance.new("UIListLayout"); ll.FillDirection = Enum.FillDirection.Horizontal
                ll.Padding = UDim.new(0, 6); ll.SortOrder = Enum.SortOrder.LayoutOrder; ll.Parent = row
                return row
            end
            local tagRow = mkRow(168 + 40)
            for k, t in ipairs(CR.Tags or {}) do
                local tag = fr(tagRow, UDim2.new(0, textW(t, 10, F.Bold) + 22, 1, 0), nil, ACC, 0.85)
                tag.LayoutOrder = k; corner(tag, 12); regAcc(tag, "BackgroundColor3")
                local tl2 = lbl(tag, t, 10, ACC, F.Bold, Enum.TextXAlignment.Center)
                tl2.Size = UDim2.new(1, 0, 1, 0); regAcc(tl2, "TextColor3")
                addIntro(tag)
            end

            fr(aw, UDim2.new(1, -32, 0, 1), UDim2.new(0, 16, 0, 202 + 40), STR, 0)

            local statRow = fr(aw, UDim2.new(1, -32, 0, 44), UDim2.new(0, 16, 0, 212 + 40), WHITE, 1)
            mkChip(statRow, 1, 3, "info",   "VERSIÓN",   "v" .. CFG.Version,    addIntro)
            mkChip(statRow, 2, 3, "layout", "PESTAÑAS",  tostring(#CFG.Tabs),   addIntro)
            mkChip(statRow, 3, 3, "zap",    "FUNCIONES", tostring(FeatureCount), addIntro)

            local socials = { { name = "Discord", url = normUrl(CFG.DiscordInvite) } }
            for _, s in ipairs(CR.Socials or {}) do
                if s.url and s.url ~= "" then socials[#socials + 1] = { name = s.name, url = normUrl(s.url) } end
            end
            local socRow = mkRow(262 + 40)
            for k, s in ipairs(socials) do
                local b = Instance.new("TextButton"); b.Text = s.name; b:SetAttribute("orig", s.name)
                b.Font = F.Bold; b.TextSize = 10; b.TextColor3 = TEXT
                b.BackgroundColor3 = PANEL; b.AutoButtonColor = false; b.LayoutOrder = k
                b.Size = UDim2.new(0, textW(s.name, 10, F.Bold) + 30, 1, 0); b.Parent = socRow
                corner(b, 12); local st = stk(b, STR, 1)
                addIntro(b); press(b)
                b.MouseEnter:Connect(function() tw(b, .12, { BackgroundColor3 = ACC, TextColor3 = onAcc() }); tw(st, .12, { Color = ACC }) end)
                b.MouseLeave:Connect(function() tw(b, .12, { BackgroundColor3 = PANEL, TextColor3 = TEXT }); tw(st, .12, { Color = STR }) end)
                b.MouseButton1Click:Connect(function()
                    local opened, copied = openLink(s.url)
                    flash(b, opened and "Abierto" or (copied and "Copiado" or "Sin acceso"))
                end)
            end

            -- Estilos de banner: foto del avatar, aurora animada, acento, blanco o negro
            local STYLES = { "Avatar", "Aurora", "Acento", "Blanco", "Negro" }
            local DARK_BASE = Color3.fromRGB(24, 24, 30)
            local function styleIdx(n) for k, s in ipairs(STYLES) do if s == n then return k end end end
            local defStyle = (photoSrc and photoSrc ~= "") and "Avatar" or "Aurora"
            local curStyle = styleIdx(Store.CreditsBanner) or styleIdx(CR.CardColor) or styleIdx(defStyle)
            local function styleColor(name)
                if name == "Blanco" then return WHITE
                elseif name == "Negro" then return DARK_BASE
                elseif name == "Aurora" then return Color3.fromRGB(12, 14, 28) end
                return ACC
            end
            local function applyStyle(animate)
                local name = STYLES[curStyle]
                local col = styleColor(name)
                local ringCol = (name == "Aurora") and ACC or ((name == "Negro") and DARK_BASE or WHITE)
                photo.Visible = (name == "Avatar")
                aurora.Visible = (name == "Aurora")
                if animate then
                    tw(banner, .3, { BackgroundColor3 = col }); tw(glow, .3, { BackgroundColor3 = ringCol }); tw(pfpStroke, .3, { Color = ringCol })
                else
                    banner.BackgroundColor3 = col; glow.BackgroundColor3 = ringCol; pfpStroke.Color = ringCol
                end
            end
            local swWrap = fr(aw, UDim2.new(0, #STYLES * 24, 0, 24), UDim2.new(1, -16, 0, 262 + 40), WHITE, 1)
            swWrap.AnchorPoint = Vector2.new(1, 0)
            local swLl = Instance.new("UIListLayout"); swLl.FillDirection = Enum.FillDirection.Horizontal
            swLl.Padding = UDim.new(0, 4); swLl.SortOrder = Enum.SortOrder.LayoutOrder
            swLl.VerticalAlignment = Enum.VerticalAlignment.Center; swLl.Parent = swWrap
            local swName = lbl(aw, "Banner: " .. STYLES[curStyle], 10, SUB, F.Med, Enum.TextXAlignment.Right)
            swName.Size = UDim2.new(0, 120, 0, 24); swName.Position = UDim2.new(1, -(16 + #STYLES * 24 + 6), 0, 262 + 40)
            swName.AnchorPoint = Vector2.new(1, 0)
            local swList = {}
            local function selectStyle(k)
                curStyle = k
                for j, sw in ipairs(swList) do
                    tw(sw.st, .15, { Color = (j == k) and TEXT or STR, Thickness = (j == k) and 2.5 or 1 })
                end
                swName.Text = "Banner: " .. STYLES[k]
                applyStyle(true)
                shinePass(1.1)
                Store.CreditsBanner = STYLES[k]; saveSettings()
            end
            for k, name in ipairs(STYLES) do
                local b = Instance.new("TextButton"); b.Text = ""; b.BackgroundColor3 = styleColor(name)
                b.Size = UDim2.new(0, 20, 0, 20); b.LayoutOrder = k; b.AutoButtonColor = false; b.Parent = swWrap
                corner(b, 10)
                if name == "Avatar" then
                    local im = Instance.new("ImageLabel"); im.Image = photoSrc; im.BackgroundTransparency = 1
                    im.ScaleType = Enum.ScaleType.Crop; im.Size = UDim2.new(1, 0, 1, 0); im.Parent = b; corner(im, 10)
                elseif name == "Aurora" then
                    b.BackgroundColor3 = WHITE
                    local g = Instance.new("UIGradient"); g.Rotation = 45
                    g.Color = ColorSequence.new(Color3.fromRGB(70, 220, 255), Color3.fromRGB(160, 90, 255)); g.Parent = b
                elseif name == "Acento" then
                    regAcc(b, "BackgroundColor3")
                end
                local st = stk(b, (k == curStyle) and TEXT or STR, (k == curStyle) and 2.5 or 1)
                local sc = addIntro(b)
                swList[k] = { b = b, st = st }
                b.MouseEnter:Connect(function() tw(sc, .1, { Scale = 1.18 }) end)
                b.MouseLeave:Connect(function() tw(sc, .1, { Scale = 1 }) end)
                b.MouseButton1Click:Connect(function() selectStyle(k) end)
            end
            applyStyle(false)
            Theme.L[#Theme.L + 1] = function(fromLoad)
                shim.Color = shimSeq()
                if fromLoad then return end
                local name = STYLES[curStyle]
                if name == "Blanco" or name == "Negro" then   -- estilos de contraste: siguen al tema
                    local k = styleIdx(Theme.Opp(Theme.Name))
                    if k then selectStyle(k) end
                end
            end
            Theme.AccL[#Theme.AccL + 1] = function() shim.Color = shimSeq(); applyStyle(false) end
        end

        -- ── Estadísticas de sesión ──
        do
            sec(p, "Estadísticas", "activity")
            local stIntro = newIntro(p)
            local stRow = fr(p, UDim2.new(1, -20, 0, 50), nil, WHITE, 1)
            local vTime = mkChip(stRow, 1, 3, "activity", "SESIÓN", "00:00", stIntro)
            local vOn   = mkChip(stRow, 2, 3, "zap", "ACTIVAS", "0", stIntro)
            local vAct  = mkChip(stRow, 3, 3, "rocket", "ACTIVACIONES", "0", stIntro)
            local function fmtTime(s)
                s = math.floor(s)
                local h, m, r = math.floor(s / 3600), math.floor(s / 60) % 60, s % 60
                if h > 0 then return string.format("%d:%02d:%02d", h, m, r) end
                return string.format("%02d:%02d", m, r)
            end
            local function paintStats()
                local n = 0
                for _, c in pairs(Controls) do
                    local ok, v = pcall(c.Get)
                    if ok and v == true then n = n + 1 end
                end
                vTime.Text = fmtTime(os.clock() - Stats.t0)
                vOn.Text = tostring(n)
                vAct.Text = tostring(Stats.activations)
            end
            paintStats()
            task.spawn(function()
                while stRow.Parent do
                    task.wait(1)
                    if p.Visible and UI.Open then paintStats() end
                end
            end)
            p:GetPropertyChangedSignal("Visible"):Connect(function() if p.Visible then paintStats() end end)
        end

        -- ── Card de Discord (datos en vivo, icono real, selector de banner) ──
        do
            sec(p, "Discord", "message")
            local dcIntro = newIntro(p)
            local BLURPLE = Color3.fromRGB(88, 101, 242)
            local DC_COLORS = {
                { name = "Blanco", col = WHITE },
                { name = "Negro",  col = Color3.fromRGB(24, 24, 30) },
            }
            local function dcIdx(n) for k, c in ipairs(DC_COLORS) do if c.name == n then return k end end end
            local dcCur = dcIdx(Store.DiscordBanner) or dcIdx(CFG.DiscordCardColor) or dcIdx(Theme.Opp(initTheme))

            local dcCard = fr(p, UDim2.new(1, -20, 0, 306), nil, CARD, 0)
            corner(dcCard, 12); stk(dcCard, STR, 1)

            local dcBanner = fr(dcCard, UDim2.new(1, -16, 0, 56), UDim2.new(0, 8, 0, 8), WHITE, 0)
            corner(dcBanner, 10)
            local dcGrad = Instance.new("UIGradient"); dcGrad.Offset = Vector2.new(-0.5, 0); dcGrad.Parent = dcBanner
            Motion.loop(dcGrad, TweenInfo.new(3.5, Enum.EasingStyle.Sine, Enum.EasingDirection.InOut, -1, true),
                { Offset = Vector2.new(0.5, 0) })

            local dcGlow = fr(dcCard, UDim2.new(0, 56, 0, 56), UDim2.new(0, 20, 0, 38), BLURPLE, 0.5)
            corner(dcGlow, 16); dcGlow:SetAttribute("NoFade", true)
            task.spawn(function()
                while dcGlow.Parent do
                    if Motion.off then task.wait(0.5); continue end
                    dcGlow.Size = UDim2.new(0, 56, 0, 56); dcGlow.Position = UDim2.new(0, 20, 0, 38)
                    dcGlow.BackgroundTransparency = 0.5
                    tw(dcGlow, 1.4, { Size = UDim2.new(0, 80, 0, 80), Position = UDim2.new(0, 8, 0, 26), BackgroundTransparency = 1 })
                    task.wait(1.8)
                end
            end)
            local dcIconBox = fr(dcCard, UDim2.new(0, 56, 0, 56), UDim2.new(0, 20, 0, 38), BLURPLE, 0)
            corner(dcIconBox, 16); stk(dcIconBox, CARD, 3)
            local dcIconImg = Instance.new("ImageLabel")
            dcIconImg.BackgroundTransparency = 1; dcIconImg.ScaleType = Enum.ScaleType.Crop
            dcIconImg.Size = UDim2.new(1, 0, 1, 0); dcIconImg.Parent = dcIconBox; corner(dcIconImg, 16)
            local dcFallbackL = lbl(dcIconBox, "D", 26, WHITE, F.Title, Enum.TextXAlignment.Center)
            dcFallbackL.Size = UDim2.new(1, 0, 1, 0)
            dcIntro(dcIconBox)

            local dcName = lbl(dcCard, "Cargando...", 16, TEXT, F.Title)
            dcName.Size = UDim2.new(1, -260, 0, 22); dcName.Position = UDim2.new(0, 88, 0, 68)
            dcName.TextTruncate = Enum.TextTruncate.AtEnd
            local dcLink = lbl(dcCard, CFG.DiscordInvite, 10, SUB, F.Mono)
            dcLink.Size = UDim2.new(1, -260, 0, 14); dcLink.Position = UDim2.new(0, 88, 0, 90)
            local dcUpd = lbl(dcCard, "Cargando…", 9, SUB, F.Med, Enum.TextXAlignment.Right)
            dcUpd.Size = UDim2.new(0, 230, 0, 14); dcUpd.Position = UDim2.new(1, -16, 0, 74); dcUpd.AnchorPoint = Vector2.new(1, 0)

            local badge = fr(dcCard, UDim2.new(0, 0, 0, 24), UDim2.new(1, -54, 0, 24), Color3.fromRGB(50, 185, 88), 0)
            badge.AnchorPoint = Vector2.new(1, 0); badge.AutomaticSize = Enum.AutomaticSize.X; corner(badge, 12)
            local bPad = Instance.new("UIPadding"); bPad.PaddingLeft = UDim.new(0, 10); bPad.PaddingRight = UDim.new(0, 10); bPad.Parent = badge
            local bLl = Instance.new("UIListLayout"); bLl.FillDirection = Enum.FillDirection.Horizontal
            bLl.Padding = UDim.new(0, 6); bLl.SortOrder = Enum.SortOrder.LayoutOrder
            bLl.VerticalAlignment = Enum.VerticalAlignment.Center; bLl.Parent = badge
            local dot = fr(badge, UDim2.new(0, 8, 0, 8), nil, Color3.fromRGB(150, 255, 170), 0)
            dot.LayoutOrder = 1; corner(dot, 4); dot:SetAttribute("NoFade", true)
            local onlineLbl = lbl(badge, "—", 11, WHITE, F.Bold)
            onlineLbl.Size = UDim2.new(0, 0, 1, 0); onlineLbl.AutomaticSize = Enum.AutomaticSize.X; onlineLbl.LayoutOrder = 2
            task.spawn(function()
                while dot.Parent do
                    if Motion.off then task.wait(0.5); continue end
                    tw(dot, .6, { BackgroundTransparency = 0.55 }); task.wait(.6)
                    tw(dot, .6, { BackgroundTransparency = 0 }); task.wait(.6)
                end
            end)
            dcIntro(badge)

            local dcRefresh = Instance.new("TextButton"); dcRefresh.Text = "↻"
            dcRefresh.Font = F.Bold; dcRefresh.TextSize = 16; dcRefresh.TextColor3 = WHITE
            dcRefresh.BackgroundColor3 = WHITE; dcRefresh.BackgroundTransparency = 0.8
            dcRefresh.Size = UDim2.new(0, 26, 0, 26); dcRefresh.Position = UDim2.new(1, -20, 0, 23)
            dcRefresh.AnchorPoint = Vector2.new(1, 0); dcRefresh.AutoButtonColor = false
            dcRefresh.Parent = dcCard; corner(dcRefresh, 13)
            dcIntro(dcRefresh)
            dcRefresh.MouseEnter:Connect(function() tw(dcRefresh, .12, { BackgroundTransparency = 0.55 }) end)
            dcRefresh.MouseLeave:Connect(function() tw(dcRefresh, .12, { BackgroundTransparency = 0.8 }) end)

            fr(dcCard, UDim2.new(1, -32, 0, 1), UDim2.new(0, 16, 0, 112), STR, 0)

            local listTitle = lbl(dcCard, "EN LÍNEA AHORA", 9, SUB, F.Bold)
            listTitle.Size = UDim2.new(1, -130, 0, 14); listTitle.Position = UDim2.new(0, 16, 0, 120)
            local list = Instance.new("ScrollingFrame")
            list.Size = UDim2.new(1, -32, 0, 112); list.Position = UDim2.new(0, 16, 0, 138)
            list.BackgroundTransparency = 1; list.BorderSizePixel = 0; list.ScrollBarThickness = 3
            list.ScrollBarImageColor3 = SUB; list.CanvasSize = UDim2.new(0, 0, 0, 0)
            list.AutomaticCanvasSize = Enum.AutomaticSize.Y; list.ScrollingDirection = Enum.ScrollingDirection.Y
            list.Parent = dcCard
            local grid = Instance.new("UIGridLayout"); grid.CellSize = UDim2.new(0.5, -8, 0, 26)
            grid.CellPadding = UDim2.new(0, 8, 0, 4); grid.SortOrder = Enum.SortOrder.LayoutOrder; grid.Parent = list
            local emptyL = lbl(dcCard, "Sin miembros en línea", 11, SUB, F.Med, Enum.TextXAlignment.Center)
            emptyL.Size = UDim2.new(1, -32, 0, 112); emptyL.Position = UDim2.new(0, 16, 0, 138); emptyL.Visible = false
            local retryB = Instance.new("TextButton"); retryB.Text = ""; retryB.BackgroundTransparency = 1
            retryB.Size = emptyL.Size; retryB.Position = emptyL.Position; retryB.Visible = false; retryB.Parent = dcCard
            local dcListOpen = not Store.DiscordListHidden
            local dcEmpty = false
            local offNoData = false

            local STATUS = {
                online = { Color3.fromRGB(70, 200, 110), "En línea" },
                idle   = { Color3.fromRGB(240, 180, 40), "Ausente" },
                dnd    = { Color3.fromRGB(230, 70, 70),  "No molestar" },
            }
            local ORDER = { online = 1, idle = 2, dnd = 3 }
            local rowsList = {}
            local function setMembers(members)
                for _, r in ipairs(rowsList) do r:Destroy() end
                rowsList = {}
                local ms = {}
                if type(members) == "table" then
                    for _, m in ipairs(members) do if type(m) == "table" then ms[#ms + 1] = m end end
                end
                table.sort(ms, function(a, b)
                    local oa, ob = ORDER[a.status or "online"] or 1, ORDER[b.status or "online"] or 1
                    if oa ~= ob then return oa < ob end
                    return string.lower(tostring(a.username or "")) < string.lower(tostring(b.username or ""))
                end)
                dcEmpty = (#ms == 0); emptyL.Visible = dcEmpty and dcListOpen
                for k = 1, math.min(#ms, 50) do
                    local m = ms[k]
                    local st = STATUS[m.status or "online"] or STATUS.online
                    local uname = tostring(m.username or "?")
                    local row = fr(list, UDim2.new(0, 0, 0, 26), nil, PANEL, 1)
                    row.LayoutOrder = k; corner(row, 8); rowsList[#rowsList + 1] = row
                    local av = fr(row, UDim2.new(0, 18, 0, 18), UDim2.new(0, 5, 0.5, -9), st[1], 0.2); corner(av, 9)
                    local ini = lbl(av, string.upper(string.sub(uname, 1, 1)), 10, WHITE, F.Bold, Enum.TextXAlignment.Center)
                    ini.Size = UDim2.new(1, 0, 1, 0)
                    local d2 = fr(row, UDim2.new(0, 7, 0, 7), UDim2.new(0, 18, 0.5, 3), st[1], 0); corner(d2, 4); stk(d2, PANEL, 1.5)
                    local nl = lbl(row, uname, 11, TEXT, F.Med)
                    nl.Size = UDim2.new(1, -118, 1, 0); nl.Position = UDim2.new(0, 30, 0, 0)
                    nl.TextTruncate = Enum.TextTruncate.AtEnd
                    local gname = (type(m.game) == "table" and m.game.name) or nil
                    local sl = lbl(row, tostring(gname or st[2]), 9, SUB, F.Med, Enum.TextXAlignment.Right)
                    sl.Size = UDim2.new(0, 84, 1, 0); sl.Position = UDim2.new(1, -90, 0, 0)
                    sl.TextTruncate = Enum.TextTruncate.AtEnd
                    task.delay(math.min(k, 12) * 0.03, function()
                        if row.Parent then tw(row, .25, { BackgroundTransparency = 0 }) end
                    end)
                    row.MouseEnter:Connect(function() tw(row, .12, { BackgroundColor3 = STR }) end)
                    row.MouseLeave:Connect(function() tw(row, .12, { BackgroundColor3 = PANEL }) end)
                end
            end

            local btnRow = fr(dcCard, UDim2.new(1, -32, 0, 32), UDim2.new(0, 16, 0, 262), WHITE, 1)

            local listToggle = Instance.new("TextButton")
            listToggle.Font = F.Bold; listToggle.TextSize = 9; listToggle.TextColor3 = SUB
            listToggle.BackgroundColor3 = PANEL; listToggle.AutoButtonColor = false
            listToggle.Size = UDim2.new(0, 82, 0, 18); listToggle.Position = UDim2.new(1, -16, 0, 118)
            listToggle.AnchorPoint = Vector2.new(1, 0); listToggle.Parent = dcCard
            corner(listToggle, 9); stk(listToggle, STR, 1)
            listToggle.MouseEnter:Connect(function() tw(listToggle, .1, { BackgroundColor3 = STR }) end)
            listToggle.MouseLeave:Connect(function() tw(listToggle, .1, { BackgroundColor3 = PANEL }) end)
            dcIntro(listToggle)
            local function setListOpen(open, animate)
                dcListOpen = open
                listToggle.Text = open and "Ocultar  ▴" or "Mostrar  ▾"
                emptyL.Visible = open and (dcEmpty or offNoData)
                retryB.Visible = open and offNoData
                local lsz = UDim2.new(1, -32, 0, open and 112 or 0)
                local bpos = UDim2.new(0, 16, 0, open and 262 or 150)
                local csz = UDim2.new(1, -20, 0, open and 306 or 194)
                if animate then
                    tw(list, .28, { Size = lsz }, QUINT); tw(btnRow, .28, { Position = bpos }, QUINT); tw(dcCard, .28, { Size = csz }, QUINT)
                else
                    list.Size = lsz; btnRow.Position = bpos; dcCard.Size = csz
                end
            end
            listToggle.MouseButton1Click:Connect(function()
                setListOpen(not dcListOpen, true)
                Store.DiscordListHidden = not dcListOpen; saveSettings()
            end)
            setListOpen(dcListOpen, false)

            local function mkDcBtn(txt, font, size, pos, bg, fg)
                local b = Instance.new("TextButton"); b.Text = txt; b:SetAttribute("orig", txt)
                b.Font = font; b.TextSize = 11; b.TextColor3 = fg; b.BackgroundColor3 = bg
                b.Size = size; b.Position = pos; b.AutoButtonColor = false; b.Parent = btnRow; corner(b, 8)
                dcIntro(b); press(b)
                return b
            end
            local openBtn = mkDcBtn("Abrir Discord", F.Bold, UDim2.new(0.54, -4, 1, 0), UDim2.new(0, 0, 0, 0), BLURPLE, WHITE)
            openBtn.MouseEnter:Connect(function() tw(openBtn, .1, { BackgroundTransparency = 0.15 }) end)
            openBtn.MouseLeave:Connect(function() tw(openBtn, .1, { BackgroundTransparency = 0 }) end)
            local copyBtn = mkDcBtn("Copiar link", F.Med, UDim2.new(0.46, -4, 1, 0), UDim2.new(0.54, 4, 0, 0), PANEL, TEXT)
            local copyStk = stk(copyBtn, STR, 1)
            copyBtn.MouseEnter:Connect(function() tw(copyBtn, .1, { BackgroundColor3 = STR }); tw(copyStk, .1, { Color = ACC }) end)
            copyBtn.MouseLeave:Connect(function() tw(copyBtn, .1, { BackgroundColor3 = PANEL }); tw(copyStk, .1, { Color = STR }) end)

            local inviteUrl = normUrl(CFG.DiscordInvite)
            local inviteCode = string.match(CFG.DiscordInvite, "discord%.gg/([%w%-_]+)")
                or string.match(CFG.DiscordInvite, "discord%.com/invite/([%w%-_]+)")
            copyBtn.MouseButton1Click:Connect(function()
                local ok = copyText(inviteUrl)
                flash(copyBtn, ok and "Copiado" or "Sin acceso")
                if ok then Notify("Link de Discord copiado", "success") end
            end)
            openBtn.MouseButton1Click:Connect(function()
                task.spawn(function()
                    local opened = false
                    -- 1) Discord de escritorio (RPC local)
                    if inviteCode then
                        local res = httpRequest({
                            Url = "http://127.0.0.1:6463/rpc?v=1", Method = "POST",
                            Headers = { ["Content-Type"] = "application/json", ["Origin"] = "https://discord.com" },
                            Body = HttpService:JSONEncode({ cmd = "INVITE_BROWSER", args = { code = inviteCode },
                                nonce = HttpService:GenerateGUID(false) }),
                        })
                        opened = (res and (res.StatusCode == 200 or res.Success == true)) or false
                    end
                    -- 2) Navegador de Roblox
                    if not opened then pcall(function() GuiService:OpenBrowserWindow(inviteUrl); opened = true end) end
                    -- 3) Respaldo: link copiado
                    local copied = copyText(inviteUrl)
                    flash(openBtn, opened and "Abriendo Discord" or (copied and "Link copiado" or "Sin acceso"))
                end)
            end)

            -- Color del banner (Blanco / Negro); el texto se adapta al contraste
            local function applyDc(animate)
                local item = DC_COLORS[dcCur]; local col = item.col
                local isLight = (item.name == "Blanco")
                local dark = col:Lerp(Color3.new(0, 0, 0), 0.22)
                local lightC = col:Lerp(WHITE, 0.16)
                dcGrad.Color = ColorSequence.new({
                    ColorSequenceKeypoint.new(0, dark), ColorSequenceKeypoint.new(0.5, lightC), ColorSequenceKeypoint.new(1, dark) })
                local fg = isLight and Color3.fromRGB(30, 30, 40) or WHITE
                openBtn.TextColor3 = fg; dcFallbackL.TextColor3 = fg; dcRefresh.TextColor3 = fg
                dcRefresh.BackgroundColor3 = isLight and Color3.new(0, 0, 0) or WHITE
                if animate then
                    tw(dcGlow, .3, { BackgroundColor3 = col }); tw(dcIconBox, .3, { BackgroundColor3 = col }); tw(openBtn, .3, { BackgroundColor3 = col })
                else
                    dcGlow.BackgroundColor3 = col; dcIconBox.BackgroundColor3 = col; openBtn.BackgroundColor3 = col
                end
            end
            local swWrap = fr(dcCard, UDim2.new(0, #DC_COLORS * 20, 0, 14), UDim2.new(0, 20, 0, 12), WHITE, 1)
            local swLl = Instance.new("UIListLayout"); swLl.FillDirection = Enum.FillDirection.Horizontal
            swLl.Padding = UDim.new(0, 6); swLl.SortOrder = Enum.SortOrder.LayoutOrder; swLl.Parent = swWrap
            local swList = {}
            local GREY = Color3.fromRGB(128, 128, 128)
            local function selectDc(k)
                dcCur = k
                for j, sw in ipairs(swList) do
                    tw(sw.st, .15, { Thickness = (j == k) and 2.5 or 1.2, Transparency = (j == k) and 0 or 0.5 })
                end
                applyDc(true)
                Store.DiscordBanner = DC_COLORS[k].name; saveSettings()
            end
            for k, c in ipairs(DC_COLORS) do
                local b = Instance.new("TextButton"); b.Text = ""; b.BackgroundColor3 = c.col
                b.Size = UDim2.new(0, 14, 0, 14); b.LayoutOrder = k; b.AutoButtonColor = false; b.Parent = swWrap
                corner(b, 7)
                local st = stk(b, GREY, (k == dcCur) and 2.5 or 1.2); st.Transparency = (k == dcCur) and 0 or 0.5
                local sc = dcIntro(b)
                swList[k] = { b = b, st = st }
                b.MouseEnter:Connect(function() tw(sc, .1, { Scale = 1.25 }) end)
                b.MouseLeave:Connect(function() tw(sc, .1, { Scale = 1 }) end)
                b.MouseButton1Click:Connect(function() selectDc(k) end)
            end
            applyDc(false)
            Theme.L[#Theme.L + 1] = function(fromLoad)
                if fromLoad then return end
                selectDc(dcIdx(Theme.Opp(Theme.Name)))
            end

            -- ── Datos en vivo: widget (miembros) + invite API (icono real) ──
            local inviteApi = inviteCode and ("https://discord.com/api/v10/invites/" .. inviteCode .. "?with_counts=true") or nil
            local iconKey = nil
            local function loadIcon(guild)
                if type(guild) ~= "table" or not guild.id or not guild.icon or iconKey == guild.icon then return end
                -- Roblox no carga URLs externas: se descarga y se usa como asset local
                local asset = fileAsset("https://cdn.discordapp.com/icons/" .. guild.id .. "/" .. guild.icon .. ".png?size=128", "UI3R_dcicon.png")
                if asset then
                    dcIconImg.Image = asset; dcFallbackL.Visible = false; iconKey = guild.icon
                end
            end
            local lastOk, lastStamp, failed, updating = nil, "", false, false
            local fails = 0
            local hasHttp = ((syn and syn.request) or (http and http.request) or http_request or request) ~= nil
            local function setOffline(off)
                offNoData = off and not lastOk
                badge.BackgroundColor3 = off and Color3.fromRGB(190, 80, 80) or Color3.fromRGB(50, 185, 88)
                dot.BackgroundColor3 = off and Color3.fromRGB(255, 190, 190) or Color3.fromRGB(150, 255, 170)
                if offNoData then
                    emptyL.Text = hasHttp and "Sin conexión · toca para reintentar" or "Tu ejecutor no soporta solicitudes HTTP"
                else
                    emptyL.Text = "Sin miembros en línea"
                end
                emptyL.Visible = dcListOpen and (dcEmpty or offNoData)
                retryB.Visible = dcListOpen and offNoData and hasHttp
            end
            local function refreshAgoText()
                if updating then return end
                if lastOk then
                    local d = os.time() - lastOk
                    local ago = (d < 60) and (d .. "s") or (math.floor(d / 60) .. "m")
                    dcUpd.Text = (failed and "Sin conexión · " or "") .. "Actualizado " .. lastStamp .. " · hace " .. ago
                else
                    dcUpd.Text = failed and "Sin conexión" or "Cargando…"
                end
            end
            local function updateDiscordCard()
                if updating then return end
                updating = true; dcUpd.Text = "Actualizando…"
                local data = fetchJson(CFG.DiscordWidgetURL)
                local inv = nil
                if inviteApi and (not data or not iconKey) then inv = fetchJson(inviteApi) end
                local guild = inv and inv.guild
                if data or inv then
                    failed = false; fails = 0
                    local nameStr = tostring((data and data.name) or (guild and guild.name) or "Discord")
                    dcName.Text = nameStr
                    if not iconKey then dcFallbackL.Text = string.upper(string.sub(nameStr, 1, 1)) end
                    local count = data and tonumber(data.presence_count) or nil
                    if not count and inv then count = tonumber(inv.approximate_presence_count) end
                    if not count then count = (data and type(data.members) == "table") and #data.members or 0 end
                    onlineLbl.Text = tostring(count) .. " online"
                    listTitle.Text = "EN LÍNEA AHORA · " .. tostring(count)
                    setMembers(data and data.members or {})
                    loadIcon(guild)
                    lastOk = os.time()
                    local okT, ts = pcall(os.date, "%H:%M:%S")
                    lastStamp = okT and tostring(ts) or ""
                else
                    failed = true; fails = fails + 1
                    if not lastOk then dcName.Text = "Discord"; onlineLbl.Text = "offline" end
                end
                setOffline(failed)
                updating = false
                refreshAgoText()
            end

            local lastManual = -10
            dcRefresh.MouseButton1Click:Connect(function()
                if updating or os.clock() - lastManual < 3 then return end
                lastManual = os.clock()
                dcRefresh.Rotation = 0
                tw(dcRefresh, .6, { Rotation = 360 })
                task.spawn(updateDiscordCard)
            end)
            retryB.MouseButton1Click:Connect(function()
                if updating or os.clock() - lastManual < 3 then return end
                lastManual = os.clock()
                task.spawn(updateDiscordCard)
            end)
            task.spawn(function()
                updateDiscordCard()
                while dcCard.Parent do
                    -- tras un fallo reintenta con espera creciente (8 s, 16 s, 32 s, máx. 60 s)
                    local waitS = failed and math.floor(math.min(8 * 2 ^ (fails - 1), 60)) or 30
                    for _ = 1, waitS do task.wait(1); refreshAgoText() end
                    updateDiscordCard()
                end
            end)
        end

        -- ── Changelog ──
        do
            sec(p, "Changelog", "layout")
            local clIntro = newIntro(p)
            for idx, e in ipairs(CFG.Changelog or {}) do
                local items = e.items or {}
                local HEAD, LINE = 40, 20
                local openH = HEAD + 8 + #items * LINE + 6
                local open = (idx == 1)
                local c = fr(p, UDim2.new(1, -20, 0, open and openH or HEAD), nil, CARD, 0)
                corner(c, 10); stk(c, STR, 1); c.ClipsDescendants = true
                clIntro(c)
                local vb = fr(c, UDim2.new(0, 54, 0, 22), UDim2.new(0, 12, 0, 9), ACC, 0.85)
                corner(vb, 7); regAcc(vb, "BackgroundColor3")
                local vl = lbl(vb, "v" .. tostring(e.v), 11, ACC, F.Bold, Enum.TextXAlignment.Center)
                vl.Size = UDim2.new(1, 0, 1, 0); regAcc(vl, "TextColor3")
                local dl = lbl(c, tostring(e.date or ""), 11, SUB, F.Med)
                dl.Size = UDim2.new(1, -120, 0, HEAD); dl.Position = UDim2.new(0, 76, 0, 0)
                local arr = lbl(c, open and "▴" or "▾", 14, ACC, F.Bold, Enum.TextXAlignment.Center)
                arr.Size = UDim2.new(0, 22, 0, HEAD); arr.Position = UDim2.new(1, -30, 0, 0); regAcc(arr, "TextColor3")
                fr(c, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 0, HEAD - 1), STR, 0)
                local body = fr(c, UDim2.new(1, 0, 0, #items * LINE + 6), UDim2.new(0, 0, 0, HEAD + 8), WHITE, 1)
                for k, t in ipairs(items) do
                    local bd = fr(body, UDim2.new(0, 4, 0, 4), UDim2.new(0, 18, 0, (k - 1) * LINE + 8), ACC, 0)
                    corner(bd, 2); regAcc(bd, "BackgroundColor3")
                    local il = lbl(body, tostring(t), 11, TEXT, F.Reg)
                    il.Size = UDim2.new(1, -44, 0, LINE); il.Position = UDim2.new(0, 30, 0, (k - 1) * LINE)
                    il.TextTruncate = Enum.TextTruncate.AtEnd
                end
                local hit = Instance.new("TextButton"); hit.Text = ""; hit.BackgroundTransparency = 1
                hit.Size = UDim2.new(1, 0, 0, HEAD); hit.Parent = c
                hit.MouseButton1Click:Connect(function()
                    open = not open
                    arr.Text = open and "▴" or "▾"
                    tw(c, .26, { Size = UDim2.new(1, -20, 0, open and openH or HEAD) }, QUINT)
                end)
            end
        end

        -- ── Agradecimientos ──
        do
            local thanks = {}
            for _, t in ipairs(CR.Thanks or {}) do
                if type(t) == "table" and t.name and t.name ~= "" then thanks[#thanks + 1] = t end
            end
            if #thanks > 0 then
                sec(p, "Agradecimientos", "star")
                local thIntro = newIntro(p)
                local ROW = 36
                local tc = fr(p, UDim2.new(1, -20, 0, #thanks * ROW + 8), nil, CARD, 0)
                corner(tc, 12); stk(tc, STR, 1); thIntro(tc)
                for k, t in ipairs(thanks) do
                    local row = Instance.new("TextButton"); row.Text = ""; row.AutoButtonColor = false
                    row.BackgroundColor3 = PANEL; row.BackgroundTransparency = 1
                    row.Size = UDim2.new(1, -16, 0, ROW - 4); row.Position = UDim2.new(0, 8, 0, 6 + (k - 1) * ROW)
                    row.Parent = tc; corner(row, 8)
                    local nl = lbl(row, tostring(t.name), 12, TEXT, F.Bold)
                    nl.Size = UDim2.new(0, 130, 1, 0); nl.Position = UDim2.new(0, 10, 0, 0)
                    local rl2 = lbl(row, tostring(t.role or ""), 11, SUB, F.Reg)
                    rl2.Size = UDim2.new(1, -190, 1, 0); rl2.Position = UDim2.new(0, 144, 0, 0)
                    rl2.TextTruncate = Enum.TextTruncate.AtEnd
                    local url = normUrl(t.url)
                    local go = lbl(row, url and "↗" or "", 13, ACC, F.Bold, Enum.TextXAlignment.Center)
                    go.Size = UDim2.new(0, 24, 1, 0); go.Position = UDim2.new(1, -30, 0, 0); regAcc(go, "TextColor3")
                    row.MouseEnter:Connect(function() tw(row, .12, { BackgroundTransparency = 0 }) end)
                    row.MouseLeave:Connect(function() tw(row, .12, { BackgroundTransparency = 1 }) end)
                    row.MouseButton1Click:Connect(function()
                        if not url then return end
                        local opened, copied = openLink(url)
                        if opened then Notify("Abriendo " .. tostring(t.name), "success")
                        elseif copied then Notify("Enlace copiado", "success")
                        else Notify("Sin acceso para abrir el enlace") end
                    end)
                end
            end
        end

        -- ── Acerca de ──
        sec(p, "Acerca de", "info")
        local ab = card(p, 48)
        local al = lbl(ab, "UI3R v" .. CFG.Version .. " — Frosted executor UI · Hecho con ♥", 11, SUB, F.Reg)
        al.TextWrapped = true; al.Size = UDim2.new(1, -28, 1, 0); al.Position = UDim2.new(0, 14, 0, 0)
    end
end

-- ══════════════════════════════════════════════════════
-- API PÚBLICA + LAUNCH
-- ══════════════════════════════════════════════════════
genv.UI3R = {
    Version  = CFG.Version,
    Flags    = Flags,       -- valores actuales: Flags["esp:ESP activo"] == true
    Controls = Controls,    -- Controls[key].Get() / .Set(v)
    Bind     = bindFlag,    -- UI3R.Bind("combat:Silent Aim", function(v) ... end)
    Notify   = Notify,
    Set      = function(key, v) local c = Controls[key]; if c then c.Set(v) end end,
    Unload   = unload,
}

-- ══════════════════════════════════════════════════════
-- GRUPOS PLEGABLES: cada sec() de una pestaña pasa a ser un recuadro que se despliega en vertical
-- ══════════════════════════════════════════════════════
local GROUP_HEAD = 60
local function makeGroup(page, tabId, title, icon, order)
    local key = "grp:" .. tabId .. ":" .. title
    local open = (Flags[key] == true)
    local g = fr(page, UDim2.new(0.5, -4, 0, GROUP_HEAD), nil, PANEL, 0)
    g.LayoutOrder = order; g.ClipsDescendants = true
    corner(g, 12)
    local gs = stk(g, STR, 1)

    local hdr = Instance.new("TextButton"); hdr.Text = ""; hdr.BackgroundTransparency = 1; hdr.AutoButtonColor = false
    hdr.Size = UDim2.new(1, 0, 0, GROUP_HEAD); hdr.Parent = g
    local ic = Instance.new("ImageLabel")
    ic.Image = ICONS[icon] or ICONS["layout"] or ""; ic.ImageColor3 = ACC
    ic.BackgroundTransparency = 1; ic.ScaleType = Enum.ScaleType.Fit
    ic.Size = UDim2.new(0, 20, 0, 20); ic.Position = UDim2.new(0, 14, 0.5, -10)
    ic.Parent = hdr; regAcc(ic, "ImageColor3")
    local tl = lbl(hdr, title, 13, TEXT, F.Bold)
    tl.Size = UDim2.new(1, -78, 0, 18); tl.Position = UDim2.new(0, 44, 0, 12); tl.TextTruncate = Enum.TextTruncate.AtEnd
    local sl = lbl(hdr, "", 10, SUB, F.Reg)
    sl.Size = UDim2.new(1, -78, 0, 14); sl.Position = UDim2.new(0, 44, 0, 32)
    local arr = lbl(hdr, "▾", 14, ACC, F.Bold, Enum.TextXAlignment.Center)
    arr.Size = UDim2.new(0, 22, 0, GROUP_HEAD); arr.Position = UDim2.new(1, -30, 0, 0); regAcc(arr, "TextColor3")
    local div = fr(g, UDim2.new(1, -24, 0, 1), UDim2.new(0, 12, 0, GROUP_HEAD - 1), STR, 0)

    local clip = fr(g, UDim2.new(1, 0, 0, 0), UDim2.new(0, 0, 0, GROUP_HEAD), WHITE, 1)
    clip.ClipsDescendants = true
    local body = fr(clip, UDim2.new(1, 0, 0, 0), nil, WHITE, 1)
    body.AutomaticSize = Enum.AutomaticSize.Y
    local bl = Instance.new("UIListLayout"); bl.SortOrder = Enum.SortOrder.LayoutOrder
    bl.Padding = UDim.new(0, 6); bl.HorizontalAlignment = Enum.HorizontalAlignment.Center; bl.Parent = body
    local bp = Instance.new("UIPadding"); bp.PaddingTop = UDim.new(0, 6); bp.PaddingBottom = UDim.new(0, 10); bp.Parent = body

    local function targets()
        local ch = math.ceil(body.AbsoluteSize.Y / (UI.Scale or 1))
        if open then return UDim2.new(1, 0, 0, GROUP_HEAD + ch), UDim2.new(1, 0, 0, ch) end
        return UDim2.new(0.5, -4, 0, GROUP_HEAD), UDim2.new(1, 0, 0, 0)
    end
    local function apply(animate)
        local gsz, csz = targets()
        div.Visible = open
        if animate then
            tw(g, .3, { Size = gsz }, QUINT); tw(clip, .3, { Size = csz }, QUINT)
            tw(arr, .25, { Rotation = open and 180 or 0 }); tw(gs, .15, { Color = open and ACC or STR })
        else
            g.Size = gsz; clip.Size = csz
            arr.Rotation = open and 180 or 0; gs.Color = open and ACC or STR
        end
    end
    local function setOpen(v)
        if open == v then return end
        open = v
        apply(true)
        Flags[key] = open or nil; saveSettings()
    end
    body:GetPropertyChangedSignal("AbsoluteSize"):Connect(function() if open then apply(false) end end)
    hdr.MouseButton1Click:Connect(function() setOpen(not open) end)
    hdr.MouseEnter:Connect(function() if not open then tw(gs, .1, { Color = ACC }) end end)
    hdr.MouseLeave:Connect(function() if not open then tw(gs, .1, { Color = STR }) end end)
    Theme.AccL[#Theme.AccL + 1] = function() apply(false) end
    apply(false)
    Groups[g] = { set = setOpen, isOpen = function() return open end }
    return g, body, sl
end

-- Secciones que NO se pliegan: se quedan a ancho completo como una card normal.
-- Para excluir una pestaña entera añade su id a NO_GROUP_TABS (p. ej. settings = true).
local NO_GROUP_TABS = {}
local NO_GROUP_SECS = { ["extra:Servidor"] = true, ["settings:Funciones activas"] = true }

local function groupPages(pages)
    for _, tab in ipairs(CFG.Tabs) do
        local page = pages[tab.id]
        if page and not NO_GROUP_TABS[tab.id] then
            local kids = {}
            for _, ch in ipairs(page:GetChildren()) do
                if ch:IsA("GuiObject") then kids[#kids + 1] = ch end
            end
            local curBody, curSub, count, n = nil, nil, 0, 0
            local function closeGroup()
                if curSub then curSub.Text = count .. (count == 1 and " opción" or " opciones") end
            end
            for _, ch in ipairs(kids) do
                n = n + 1
                local secTitle = ch:GetAttribute("UI3RSec")
                if secTitle and NO_GROUP_SECS[tab.id .. ":" .. secTitle] then
                    closeGroup(); curBody = nil; curSub = nil
                    ch.LayoutOrder = n          -- conserva el título; sus tarjetas siguen sueltas a ancho completo
                elseif secTitle then
                    closeGroup()
                    local _, body, sub = makeGroup(page, tab.id, secTitle, ch:GetAttribute("UI3RIcon"), n)
                    curBody, curSub, count = body, sub, 0
                    ch:Destroy()
                elseif curBody then
                    count = count + 1
                    ch.LayoutOrder = count
                    ch.Parent = curBody
                else
                    ch.LayoutOrder = n
                    local sz = ch.Size
                    if sz.X.Scale == 1 and sz.X.Offset == -20 then ch.Size = UDim2.new(1, 0, sz.Y.Scale, sz.Y.Offset) end
                end
            end
            closeGroup()
        end
    end
end

local function launchUI()
    local ui = buildUI()
    populate(ui.Pages, ui.Gui, ui.BgImg)
    groupPages(ui.Pages)                                 -- cada sección pasa a ser un recuadro plegable
    buildFloatButtons(ui.Gui)
    for _, f in ipairs(Theme.L) do pcall(f, true) end   -- sincroniza listeners con el tema inicial
    applyAcc()                                           -- contraste correcto si el acento es blanco
    for _, f in ipairs(Pending) do pcall(f) end          -- aplica los valores guardados con callback
end

runIntro(function()
    local ok, err = pcall(launchUI)
    if not ok then warn("[UI3R] error al construir la UI: " .. tostring(err)) end
end)

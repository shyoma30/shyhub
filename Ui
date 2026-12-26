--------------------------------------------------------------------------------
-- Versik Core  ·  v4.1 (Winter / Noel Edition)
-- Refined visual hierarchy, leak-free lifecycle, fast startup & holiday polish
--------------------------------------------------------------------------------
local LOGO_URL     = "https://i.imgur.com/CVA09x9.png"
local DISCORD_CODE = "dteHcrmBk"
local DISCORD_URL  = "https://discord.gg/" .. DISCORD_CODE

local CREDITS_DATA = {
	Founder   = { Name = "shyoma30", Role = "Founder & Lead Developer", Badge = "FOUNDER", Color = Color3.fromRGB(232, 185, 96) },
	CoFounder = { Name = "jamal9eats", Role = "Co-Founder & Core Developer", Badge = "CO-FOUNDER", Color = Color3.fromRGB(116, 178, 240) },
	Testers   = {
		{ Name = "itzzzzjosh098", Role = "Official Quality Tester", Badge = "TESTER", Color = Color3.fromRGB(82, 198, 138) },
		{ Name = "chaosburger66yt", Role = "Official Quality Tester", Badge = "TESTER", Color = Color3.fromRGB(82, 198, 138) },
	},
}

local HttpService      = game:GetService("HttpService")
local Players          = game:GetService("Players")
local TweenService     = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService       = game:GetService("RunService")
local Lighting         = game:GetService("Lighting")
local StatsService     = game:GetService("Stats")
local GuiService       = game:GetService("GuiService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui   = LocalPlayer:WaitForChild("PlayerGui")

local function detectMobile()
	local cam = workspace.CurrentCamera
	local vp = cam and cam.ViewportSize or Vector2.new(1280, 720)
	if UserInputService.TouchEnabled and (not UserInputService.KeyboardEnabled or vp.X < 920 or vp.Y < 560) then
		return true
	end
	if GuiService:IsTenFootInterface() then return false end
	return UserInputService.TouchEnabled and not UserInputService.MouseEnabled
end
local IsMobile = detectMobile()

local sin, cos, abs, floor, clamp, max, min, random, sqrt, atan2, deg, pi =
	math.sin, math.cos, math.abs, math.floor, math.clamp, math.max, math.min, math.random, math.sqrt, math.atan2, math.deg, math.pi
local udim2FromScale, udim2FromOffset, udim2New = UDim2.fromScale, UDim2.fromOffset, UDim2.new

--------------------------------------------------------------------------------
-- Themes & Custom Theme Engine
--------------------------------------------------------------------------------
local c = Color3.fromRGB
local WHITE = c(255, 255, 255)
local THEME_ROLES = { "Background", "Surface", "Element", "Hover", "Stroke", "Accent", "Accent2", "Text", "SubText" }

local function theme(bg, surface, element, hover, stroke, accent, text, sub, accent2)
	return {
		Background = bg, Surface = surface, Element = element, Hover = hover,
		Stroke = stroke, Accent = accent, Text = text, SubText = sub, Accent2 = accent2,
	}
end

local Themes = {
	-- Refined holiday default: deep spruce-slate with cranberry red & warm champagne gold
	["Winter Noel"]  = theme(c(12,17,16), c(18,25,23), c(24,33,30), c(32,44,40), c(48,66,59), c(216,74,82), c(242,246,244), c(146,166,158), c(232,188,104)),
	Christmas        = theme(c(11,18,14), c(16,26,20), c(22,36,28), c(29,47,37), c(44,68,54), c(214,64,72), c(242,247,244), c(144,170,154), c(72,188,118)),
	Yuletide         = theme(c(19,13,14), c(27,18,20), c(37,25,28), c(49,34,37), c(72,50,54), c(228,186,98), c(248,243,238), c(174,152,148), c(208,68,74)),
	Frostbite        = theme(c(11,16,23), c(16,23,33), c(22,32,46), c(30,43,62), c(46,64,88), c(132,204,246), c(238,245,252), c(142,164,188), c(204,232,250)),
	["Candy Cane"]   = theme(c(20,13,16), c(29,18,22), c(40,26,31), c(52,34,40), c(76,49,58), c(232,84,104), c(252,246,248), c(182,154,162), c(248,224,230)),
	Gingerbread      = theme(c(20,15,11), c(29,21,16), c(40,29,22), c(52,38,29), c(76,56,42), c(214,142,78), c(248,241,234), c(174,152,134), c(224,92,82)),
	Polar            = theme(c(12,19,26), c(18,28,38), c(25,39,52), c(34,52,69), c(50,74,98), c(154,220,248), c(240,248,254), c(148,176,196), c(114,174,236)),
	Mistletoe        = theme(c(11,20,16), c(16,30,23), c(23,41,32), c(31,54,42), c(46,78,61), c(92,202,134), c(238,248,242), c(144,176,156), c(224,80,90)),
	Hearthfire       = theme(c(21,13,10), c(31,19,14), c(43,27,20), c(56,36,27), c(82,52,38), c(236,138,68), c(252,242,234), c(180,150,136), c(242,198,98)),
	Evergreen        = theme(c(10,17,13), c(15,25,19), c(21,35,26), c(29,47,35), c(44,70,52), c(74,186,112), c(236,246,238), c(142,172,150), c(224,186,92)),
	Silverbell       = theme(c(15,18,22), c(22,26,32), c(31,37,46), c(42,50,62), c(62,72,88), c(206,218,238), c(244,247,252), c(152,164,182), c(146,184,236)),
	Nutcracker       = theme(c(21,12,14), c(31,18,21), c(43,25,29), c(57,33,39), c(82,48,56), c(234,188,88), c(250,243,238), c(180,152,154), c(216,68,80)),
	Versik           = theme(c(12,11,18), c(18,16,27), c(25,22,38), c(34,30,52), c(54,47,82), c(148,102,242), c(242,240,252), c(154,146,182), c(78,204,242)),
	["Versik Gold"]  = theme(c(13,12,16), c(20,18,24), c(28,25,34), c(38,34,46), c(60,54,74), c(238,188,86), c(248,245,238), c(168,160,146), c(232,126,72)),
	["Versik Red"]   = theme(c(15,10,13), c(23,14,19), c(33,20,27), c(44,27,36), c(68,40,54), c(230,68,96), c(250,240,244), c(178,144,158), c(172,96,232)),
	Nord             = theme(c(36,41,51), c(46,52,64), c(59,66,82), c(67,76,94), c(76,86,106), c(136,192,208), c(236,239,244), c(165,176,194), c(129,161,193)),
	Catppuccin       = theme(c(24,24,37), c(30,30,46), c(49,50,68), c(69,71,90), c(88,91,112), c(203,166,247), c(205,214,244), c(166,173,200), c(245,194,231)),
	TokyoNight       = theme(c(22,22,30), c(26,27,38), c(36,40,59), c(47,53,77), c(65,72,104), c(122,162,247), c(192,202,245), c(130,140,184), c(187,154,247)),
	Midnight         = theme(c(11,11,15), c(17,17,23), c(24,24,33), c(32,32,44), c(46,46,62), c(124,112,242), c(238,238,248), c(146,146,170), c(88,168,242)),
	Obsidian         = theme(c(8,8,10), c(13,13,17), c(20,20,26), c(27,27,35), c(42,42,54), c(152,166,246), c(238,240,248), c(136,140,158), c(96,214,226)),
	Snow             = theme(c(236,239,245), c(246,248,252), c(255,255,255), c(232,236,244), c(204,212,226), c(198,62,72), c(24,28,38), c(104,114,134), c(48,136,96)),
	Mono             = theme(c(13,13,14), c(20,20,21), c(28,28,30), c(38,38,41), c(56,56,60), c(232,232,235), c(245,245,247), c(150,150,156), c(162,162,170)),
	Crimson          = theme(c(20,10,12), c(30,15,18), c(42,21,25), c(56,28,33), c(80,38,46), c(222,68,84), c(248,238,240), c(178,142,148), c(238,132,96)),
	Aurora           = theme(c(10,22,20), c(15,32,28), c(21,45,39), c(28,59,51), c(38,82,68), c(52,190,142), c(236,246,242), c(140,174,162), c(64,192,226)),
	Glacier          = theme(c(11,19,25), c(16,28,37), c(23,39,51), c(31,52,67), c(46,74,96), c(142,218,244), c(240,248,254), c(146,178,196), c(186,166,240)),
	Dracula          = theme(c(24,25,33), c(33,34,44), c(44,46,58), c(56,58,73), c(78,80,100), c(189,147,249), c(248,248,242), c(160,165,190), c(255,121,198)),
	Gruvbox          = theme(c(29,32,33), c(40,40,40), c(60,56,54), c(80,73,69), c(102,92,84), c(242,134,42), c(235,219,178), c(168,153,132), c(244,189,62)),
	RoseGold         = theme(c(22,16,17), c(32,24,26), c(44,33,36), c(58,43,47), c(82,62,67), c(232,162,158), c(250,242,242), c(182,154,154), c(246,198,176)),
	Mocha            = theme(c(20,16,14), c(29,23,20), c(40,32,28), c(52,42,37), c(74,60,52), c(216,166,124), c(246,238,232), c(174,156,144), c(242,198,154)),
	Sakura           = theme(c(24,15,20), c(35,22,29), c(48,30,40), c(62,39,52), c(88,56,74), c(242,138,178), c(252,242,246), c(186,152,166), c(248,188,154)),
	Ocean            = theme(c(9,18,27), c(14,26,39), c(20,37,54), c(27,49,70), c(38,66,94), c(72,192,242), c(234,246,254), c(134,166,186), c(84,132,240)),
	Matcha           = theme(c(16,20,15), c(23,29,21), c(32,40,29), c(42,52,37), c(58,72,51), c(156,204,112), c(240,246,236), c(155,170,144), c(216,222,126)),
	Emerald          = theme(c(9,18,14), c(14,27,21), c(20,39,30), c(27,52,40), c(40,76,58), c(58,204,136), c(236,248,242), c(138,174,156), c(134,234,186)),
	Krampus          = theme(c(16,9,11), c(24,13,16), c(34,19,23), c(46,25,31), c(68,36,44), c(208,48,64), c(246,234,238), c(168,136,144), c(154,178,208)),
	Wintergreen      = theme(c(9,20,18), c(14,30,26), c(20,42,36), c(27,56,48), c(40,80,69), c(88,226,188), c(236,250,246), c(142,182,170), c(168,242,222)),
	Sugarplum        = theme(c(18,12,24), c(27,18,35), c(38,26,49), c(50,34,65), c(72,50,94), c(206,134,242), c(246,238,252), c(174,150,194), c(242,158,210)),
}

local BuiltInThemes = {}
for k in pairs(Themes) do BuiltInThemes[k] = true end

local ThemeNames = {
	"Winter Noel", "Christmas", "Yuletide", "Frostbite", "Candy Cane", "Gingerbread", "Polar",
	"Mistletoe", "Hearthfire", "Evergreen", "Silverbell", "Nutcracker", "Krampus", "Wintergreen", "Sugarplum",
	"Versik", "Versik Gold", "Versik Red", "Nord", "Catppuccin", "TokyoNight", "Midnight", "Obsidian",
	"Snow", "Mono", "Crimson", "Aurora", "Glacier", "Dracula", "Gruvbox", "RoseGold", "Mocha", "Sakura",
	"Ocean", "Matcha", "Emerald",
}
local StyleNames = {}
local CustomThemes = {}
local galleryHooks = {}

local function serializeTheme(th)
	local out = {}
	for _, role in ipairs(THEME_ROLES) do
		local col = th[role]
		if typeof(col) == "Color3" then out[role] = col:ToHex() end
	end
	return out
end

local function deserializeTheme(tbl)
	if type(tbl) ~= "table" then return nil end
	local out = {}
	local fallback = Themes["Winter Noel"]
	for _, role in ipairs(THEME_ROLES) do
		local hex = tbl[role]
		local ok, col = false, nil
		if type(hex) == "string" then
			hex = hex:gsub("#", ""):gsub("%s", "")
			ok, col = pcall(Color3.fromHex, hex)
		end
		out[role] = (ok and col) or fallback[role]
	end
	return out
end

local function fireGalleryHooks()
	for i = #galleryHooks, 1, -1 do
		local ok, keep = pcall(galleryHooks[i])
		if not ok or keep == false then table.remove(galleryHooks, i) end
	end
end

--------------------------------------------------------------------------------
-- Core State & Config
--------------------------------------------------------------------------------
local Lib = {
	Themes = Themes,
	ThemeNames = ThemeNames,
	CustomThemes = CustomThemes,
	StyleNames = StyleNames,
	IsMobile = IsMobile,
	Logo = LOGO_URL,
	Version = "4.1",
}
local State = { Theme = "Winter Noel", Accent = nil, BaseAccent = nil, Rounding = 1, Opacity = 0.96, Scale = 1, Listening = false }

Lib.UI = {
	fx = {
		on = true, menuOnly = true, style = "Nordic Snowfall", tint = "Style",
		opacity = 0.80, density = IsMobile and 0.6 or 0.95, speed = 0.9, deco = true, lightning = false,
		vignette = true, vignetteStrength = 0.36, fade = 0.8, trail = false, burst = true,
		interactive = not IsMobile, bokeh = true,
	},
	stats = {
		on = true, logo = true, name = not IsMobile, ping = true, fps = true, players = not IsMobile, time = false,
		quality = true, scale = IsMobile and 0.88 or 1, opacity = 0.96, preset = "Top Center",
	},
	keys = {
		on = not IsMobile, showUnbound = true, maxRows = 7, scale = 1, opacity = 0.96,
		collapsed = false, menu = "",
	},
	look = {
		theme = "", accent = "", customAccent = false, rainbow = false, rainbowSpeed = 1,
		border = false, glow = true, blur = false, ripple = true, shimmer = true, lights = true,
		snowCap = true, opacity = 0.96, rounding = 1, scale = 1,
		vBg = false, vBgStyle = "Minimal Corner", vBgOpacity = 0.25, vBgAnim = false,
		moveFade = true, moveFadeAmount = 0.32, moveFadeSpeed = 8,
	},
}
Lib.Registry = { extra = {}, built = {}, window = nil }
Lib.AutoSave = true
Lib.SavedBinds = {}

local UI, Registry = Lib.UI, Lib.Registry
Registry.list, Registry.byId, Registry.feats = {}, {}, {}
Registry.tabs, Registry.sections, Registry.config = {}, {}, {}

function Registry.add(h)
	Registry.built[h.Def.Name] = h
	local saved = Lib.SavedBinds and Lib.SavedBinds[h.Def.Name]
	if saved then
		local ok, k = pcall(function() return Enum.KeyCode[saved] end)
		if ok and k then h.key = k end
	end
	if Lib.Hud and Lib.Hud.addFeature then Lib.Hud.addFeature(h) end
end

local CONFIG_FILE = "Versik_noel_config.json"
local CONFIG_GROUPS = { "fx", "stats", "keys", "look" }
local function canFile()
	return typeof(writefile) == "function" and typeof(readfile) == "function" and typeof(isfile) == "function"
end

function Lib:SaveConfig()
	if not canFile() then return end
	local binds, feats, customOut = {}, {}, {}
	for name, h in pairs(Registry.built) do
		if h.key then binds[name] = h.key.Name end
	end
	for id, h in pairs(Registry.feats) do
		feats[id] = { on = h.state, values = h.values }
	end
	for name, th in pairs(CustomThemes) do
		customOut[name] = serializeTheme(th)
	end
	pcall(function()
		writefile(CONFIG_FILE, HttpService:JSONEncode({
			fx = UI.fx, stats = UI.stats, keys = UI.keys, look = UI.look,
			binds = binds, features = feats, customThemes = customOut,
		}))
	end)
end

function Lib:LoadConfig()
	if not canFile() then return end
	pcall(function()
		local path = isfile(CONFIG_FILE) and CONFIG_FILE or (isfile("Versik_config.json") and "Versik_config.json" or (isfile("SHub_config.json") and "SHub_config.json" or nil))
		if not path then return end
		local data = HttpService:JSONDecode(readfile(path))
		if type(data.customThemes) == "table" then
			for name, raw in pairs(data.customThemes) do
				if type(name) == "string" and name ~= "" and not BuiltInThemes[name] then
					local th = deserializeTheme(raw)
					if th then
						CustomThemes[name] = th
						Themes[name] = th
						if not table.find(ThemeNames, name) then table.insert(ThemeNames, name) end
					end
				end
			end
		end
		for _, group in ipairs(CONFIG_GROUPS) do
			for k, v in pairs(data[group] or {}) do
				local cur = UI[group][k]
				if cur ~= nil and typeof(v) == typeof(cur) then UI[group][k] = v end
			end
		end
		if IsMobile then UI.keys.on = false end
		Lib.SavedBinds = data.binds or {}
		Registry.config = type(data.features) == "table" and data.features or {}
	end)
end

local saving = false
local function saveSoon()
	if not Lib.AutoSave or saving then return end
	saving = true
	task.delay(1, function() saving = false; Lib:SaveConfig() end)
end

--------------------------------------------------------------------------------
-- Lifetime Tracking, Animation Primitives & Pooled Helpers
--------------------------------------------------------------------------------
local refreshers, corners, glassList, conns, spinners = {}, {}, {}, {}, {}
local orders = setmetatable({}, { __mode = "k" })
local cardStroke = setmetatable({}, { __mode = "k" })
local activeTweens = setmetatable({}, { __mode = "k" })
local currentWindowAlive = false
local sessionId = 0

-- Architectural easing curves: crisp, restrained, zero gimmicky bounce
local MICRO  = TweenInfo.new(0.08, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local FAST   = TweenInfo.new(0.14, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local SLOW   = TweenInfo.new(0.24, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
local PANEL  = TweenInfo.new(0.28, Enum.EasingStyle.Exponential, Enum.EasingDirection.Out)
local SETTLE = TweenInfo.new(0.22, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
local PRESS  = TweenInfo.new(0.18, Enum.EasingStyle.Back, Enum.EasingDirection.Out)
local FONT   = Enum.Font.GothamMedium
local BOLD   = Enum.Font.GothamBold

local function kp(t, v) return NumberSequenceKeypoint.new(t, v) end
local function ckp(t, v) return ColorSequenceKeypoint.new(t, v) end

local function shiftHue(col, d)
	local h, s, v = col:ToHSV()
	return Color3.fromHSV((h + d) % 1, s, v)
end

local function C(role)
	local t = Themes[State.Theme] or Themes["Winter Noel"]
	if role == "Accent" then
		return State.Accent or t.Accent or Themes["Winter Noel"].Accent
	elseif role == "Accent2" then
		if State.Accent then return shiftHue(State.Accent, 0.1) end
		return t.Accent2 or shiftHue(t.Accent, 0.1)
	end
	return t[role] or Themes["Winter Noel"][role] or WHITE
end

local function onAccent()
	local a = C("Accent")
	local lum = 0.299 * a.R + 0.587 * a.G + 0.114 * a.B
	return lum > 0.62 and c(16, 18, 22) or WHITE
end

local function tween(obj, props, info)
	if not obj or not obj.Parent then return end
	if info == false then
		local prev = activeTweens[obj]
		if prev then prev:Cancel(); activeTweens[obj] = nil end
		for k, v in pairs(props) do obj[k] = v end
		return
	end
	local prev = activeTweens[obj]
	if prev then prev:Cancel() end
	local tw = TweenService:Create(obj, info or FAST, props)
	activeTweens[obj] = tw
	tw:Play()
	return tw
end

local function make(class, props, children)
	local inst = Instance.new(class)
	local parent
	for k, v in pairs(props or {}) do
		if k == "Parent" then parent = v else inst[k] = v end
	end
	if children then
		for i = 1, #children do children[i].Parent = inst end
	end
	inst.Parent = parent
	return inst
end

local function connect(signal, fn)
	local con = signal:Connect(fn)
	table.insert(conns, con)
	return con
end

local function bind(inst, prop, role)
	inst[prop] = C(role)
	table.insert(refreshers, {
		owner = inst,
		fn = function(t)
			if t == false then inst[prop] = C(role)
			else tween(inst, { [prop] = C(role) }, t) end
		end,
	})
end

local function reg(fn, owner)
	table.insert(refreshers, { owner = owner, fn = fn })
	fn(false)
end

local function refreshAll(info)
	for i = #refreshers, 1, -1 do
		local entry = refreshers[i]
		if entry.owner ~= nil and entry.owner.Parent == nil then
			table.remove(refreshers, i)
		else
			local ok = pcall(entry.fn, info)
			if not ok then table.remove(refreshers, i) end
		end
	end
end

local function pruneRegistry()
	for i = #refreshers, 1, -1 do
		local e = refreshers[i]
		if e.owner ~= nil and e.owner.Parent == nil then table.remove(refreshers, i) end
	end
	for i = #corners, 1, -1 do
		if corners[i].c.Parent == nil then table.remove(corners, i) end
	end
	for i = #glassList, 1, -1 do
		if glassList[i].f.Parent == nil then table.remove(glassList, i) end
	end
	for i = #spinners, 1, -1 do
		if spinners[i].g.Parent == nil then table.remove(spinners, i) end
	end
end

local function round(inst, r)
	local corner = make("UICorner", { CornerRadius = UDim.new(0, floor(r * State.Rounding + 0.5)), Parent = inst })
	table.insert(corners, { c = corner, r = r })
	return corner
end

local function pill(inst)
	return make("UICorner", { CornerRadius = UDim.new(1, 0), Parent = inst })
end

local function outline(inst, role, thickness)
	local s = make("UIStroke", { Thickness = thickness or 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = inst })
	bind(s, "Color", role or "Stroke")
	return s
end

local function accentGradient(parent, rot)
	local g = make("UIGradient", { Rotation = rot or 0, Parent = parent })
	reg(function()
		local a1 = C("Accent")
		local a2 = a1:Lerp(C("Accent2"), 0.55)
		g.Color = ColorSequence.new(a1, a2)
	end, g)
	return g
end

local function spinStroke(inst, thick)
	local s = make("UIStroke", { Thickness = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = inst })
	local g = make("UIGradient", { Transparency = NumberSequence.new({ kp(0, 0), kp(0.5, 0.55), kp(1, 0) }), Parent = s })
	table.insert(spinners, { s = s, g = g, ofs = random(0, 360) })
	reg(function()
		local on = UI.look.border
		g.Enabled = on
		if on then
			g.Color = ColorSequence.new({ ckp(0, C("Accent")), ckp(0.5, C("Accent2")), ckp(1, C("Accent")) })
			s.Color = WHITE
			s.Thickness = thick or 1.2
			s.Transparency = 0.16
		else
			s.Color = C("Stroke")
			s.Thickness = 1
			s.Transparency = 0.38
		end
	end, s)
	return s, g
end

local function label(parent, txt, o)
	o = o or {}
	local l = make("TextLabel", {
		Parent = parent,
		BackgroundTransparency = 1,
		Text = txt,
		Font = o.Font or FONT,
		TextSize = o.Size or 12,
		TextXAlignment = o.AlignX or Enum.TextXAlignment.Left,
		TextYAlignment = Enum.TextYAlignment.Center,
		TextWrapped = o.Wrap or false,
		Size = o.Box or udim2New(1, 0, 1, 0),
		Position = o.Pos or udim2New(),
		AutomaticSize = o.Auto or Enum.AutomaticSize.None,
		ZIndex = o.Z or 1,
	})
	if o.Role ~= false then bind(l, "TextColor3", o.Role or "Text") end
	return l
end

local function nextOrder(p)
	orders[p] = (orders[p] or 0) + 1
	return orders[p]
end

local function registerGlass(f, mult)
	local entry = { f = f, mult = mult or 1 }
	f.BackgroundTransparency = clamp(1 - State.Opacity * entry.mult, 0, 0.94)
	table.insert(glassList, entry)
end

local function card(parent, h)
	local f = make("Frame", { Size = udim2New(1, 0, 0, h), BorderSizePixel = 0, ClipsDescendants = true, LayoutOrder = nextOrder(parent), Parent = parent })
	bind(f, "BackgroundColor3", "Element")
	registerGlass(f, 0.95)
	round(f, 5)
	local s = outline(f, "Stroke")
	s.Transparency = 0.56
	cardStroke[f] = s
	return f
end

local function isPress(i)
	return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch
end

local function hover(hit, f)
	local s = cardStroke[f]
	local sc = nil
	hit.MouseEnter:Connect(function()
		tween(f, { BackgroundColor3 = C("Hover") }, FAST)
		if s then tween(s, { Color = C("Accent"):Lerp(C("Stroke"), 0.38), Transparency = 0.28 }, FAST) end
		if UI.look.shimmer and f.ClipsDescendants then
			local sheen = make("Frame", {
				Size = udim2New(0.28, 0, 2.2, 0), AnchorPoint = Vector2.new(0.5, 0.5),
				Position = udim2FromScale(-0.22, 0.5), Rotation = 22,
				BackgroundColor3 = WHITE, BackgroundTransparency = 0.93, BorderSizePixel = 0, ZIndex = 0, Parent = f,
			})
			make("UIGradient", { Transparency = NumberSequence.new({ kp(0, 1), kp(0.5, 0), kp(1, 1) }), Parent = sheen })
			tween(sheen, { Position = udim2FromScale(1.25, 0.5), BackgroundTransparency = 1 }, TweenInfo.new(0.45, Enum.EasingStyle.Quad, Enum.EasingDirection.Out))
			task.delay(0.48, function() if sheen.Parent then sheen:Destroy() end end)
		end
	end)
	hit.MouseLeave:Connect(function()
		tween(f, { BackgroundColor3 = C("Element") }, FAST)
		if sc and sc.Parent then tween(sc, { Scale = 1 }, FAST) end
		if s then tween(s, { Color = C("Stroke"), Transparency = 0.56 }, FAST) end
	end)
	hit.MouseButton1Down:Connect(function()
		sc = sc or f:FindFirstChildOfClass("UIScale") or make("UIScale", { Scale = 1, Parent = f })
		tween(sc, { Scale = 0.988 }, MICRO)
	end)
	hit.MouseButton1Up:Connect(function()
		if sc and sc.Parent then tween(sc, { Scale = 1 }, PRESS) end
	end)
end

-- Rate-limited ripple with expanding inner + outer frost ring
local activeRipples = 0
local function ripple(f)
	if not UI.look.ripple or not f or not f.Parent or activeRipples >= 6 then return end
	local absPos, size = f.AbsolutePosition, f.AbsoluteSize
	if size.X < 1 or size.Y < 1 then return end
	local m = UserInputService:GetMouseLocation()
	local rx = clamp((m.X - absPos.X) / size.X, 0, 1)
	local ry = clamp((m.Y - absPos.Y) / size.Y, 0, 1)
	local d = max(size.X, size.Y) * 2.1
	activeRipples += 1
	local r = make("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(rx, ry), Size = udim2FromScale(0, 0),
		BackgroundColor3 = C("Accent"), BackgroundTransparency = 0.80, BorderSizePixel = 0, ZIndex = 0, Parent = f,
	})
	pill(r)
	local ring = make("UIStroke", { Color = C("Accent2"), Thickness = 1.2, Transparency = 0.4, Parent = r })
	local rInfo = TweenInfo.new(0.42, Enum.EasingStyle.Quart, Enum.EasingDirection.Out)
	tween(r, { Size = udim2FromScale(d / size.X, d / size.Y), BackgroundTransparency = 1 }, rInfo)
	tween(ring, { Transparency = 1 }, rInfo)
	task.delay(0.46, function()
		activeRipples = max(0, activeRipples - 1)
		if r.Parent then r:Destroy() end
	end)
end

-- Leak-free draggable: InputChanged/InputEnded only connected WHILE dragging!
local function makeDraggable(handle, target)
	local dragging, moved = false, false
	local moveCon, endCon
	local dragInfo = TweenInfo.new(0.05, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
	local function stopDrag()
		dragging = false
		if moveCon then moveCon:Disconnect(); moveCon = nil end
		if endCon then endCon:Disconnect(); endCon = nil end
	end
	handle.InputBegan:Connect(function(i)
		if not isPress(i) then return end
		stopDrag()
		dragging, moved = true, false
		local active = i
		local startPos, startUDim = i.Position, target.Position
		moveCon = UserInputService.InputChanged:Connect(function(ev)
			if ev == active or ev.UserInputType == Enum.UserInputType.MouseMovement or ev.UserInputType == Enum.UserInputType.Touch then
				local d = ev.Position - startPos
				if d.Magnitude > 5 then moved = true end
				if moved and target.Parent then
					TweenService:Create(target, dragInfo, {
						Position = udim2New(startUDim.X.Scale, startUDim.X.Offset + d.X, startUDim.Y.Scale, startUDim.Y.Offset + d.Y),
					}):Play()
				end
			end
		end)
		endCon = UserInputService.InputEnded:Connect(function(ev)
			if ev == active or (isPress(ev) and active.UserInputType == ev.UserInputType) then
				stopDrag()
			end
		end)
		table.insert(conns, moveCon)
		table.insert(conns, endCon)
	end)
	return { moved = function() return moved end, isDragging = function() return dragging end }
end

local function fit(w, h)
	local cam = workspace.CurrentCamera
	if not cam then return 1 end
	local vp = cam.ViewportSize
	local pad = IsMobile and 14 or 24
	return clamp(min((vp.X - pad) / w, (vp.Y - pad) / h), 0.38, 1)
end

-- Fast logo resolver: checks local disk cache before making any HTTP request
local cachedLogoAsset = nil
local logoFetching = false
local logoCallbacks = {}

local function resolveLogo(image, cb)
	image = (image ~= nil and image ~= "") and image or LOGO_URL
	if image == nil or image == "" then return end
	if typeof(image) == "number" or (typeof(image) == "string" and image:match("^%d+$")) then
		return task.spawn(cb, "rbxassetid://" .. image)
	end
	if typeof(image) ~= "string" then return end
	if image:match("^rbxasset") then return task.spawn(cb, image) end
	if image == LOGO_URL and cachedLogoAsset then return task.spawn(cb, cachedLogoAsset) end
	table.insert(logoCallbacks, cb)
	if logoFetching then return end
	logoFetching = true

	task.spawn(function()
		local assetUrl = nil
		local getAsset = getcustomasset or getsynasset
		-- 1) Fast path: check cached file on disk first
		if getAsset and typeof(isfile) == "function" then
			for _, fName in ipairs({ "Versik_logo.png", "Versik_logo.jpg" }) do
				if isfile(fName) then
					local aok, asset = pcall(getAsset, fName)
					if aok and asset then assetUrl = asset; break end
				end
			end
		end
		-- 2) Network fallback only if not cached
		if not assetUrl then
			local req = (syn and syn.request) or http_request or request
			if req and typeof(writefile) == "function" and getAsset then
				local ok, res = pcall(req, { Url = image, Method = "GET" })
				if ok and res and res.Body and #res.Body > 0 then
					local data = res.Body
					local isPng = data:sub(1, 4) == "\137PNG"
					local isJpg = data:sub(1, 3) == "\255\216\255"
					if isPng or isJpg then
						local file = "Versik_logo" .. (isPng and ".png" or ".jpg")
						if pcall(writefile, file, data) then
							local aok, asset = pcall(getAsset, file)
							if aok and asset then assetUrl = asset end
						end
					end
				end
			end
		end
		cachedLogoAsset = assetUrl
		logoFetching = false
		if assetUrl and currentWindowAlive then
			for _, fn in ipairs(logoCallbacks) do task.spawn(fn, assetUrl) end
		end
		table.clear(logoCallbacks)
	end)
end

local function logoImage(parent, image, textObj, radius)
	resolveLogo(image, function(asset)
		if not parent.Parent then return end
		local img = make("ImageLabel", {
			Name = "LogoImage", Size = udim2FromScale(1, 1), Position = udim2FromScale(0, 0),
			BackgroundTransparency = 1, BorderSizePixel = 0, Image = asset, ScaleType = Enum.ScaleType.Fit,
			ZIndex = parent.ZIndex + 1, Parent = parent,
		})
		round(img, radius or 6)
		local t0 = os.clock()
		while img.Parent and not img.IsLoaded and os.clock() - t0 < 2.5 do task.wait(0.05) end
		if not img.Parent then return end
		if not img.IsLoaded then img:Destroy() return end
		parent.BackgroundTransparency = 1
		local ring = parent:FindFirstChildOfClass("UIStroke")
		if ring then ring.Enabled = false end
		local grad = parent:FindFirstChildOfClass("UIGradient")
		if grad then grad.Enabled = false end
		if textObj then textObj.TextTransparency = 1 end
	end)
end

local function logoTile(parent, size, radius, letter, image, pos, textSize)
	local logo = make("Frame", { Size = udim2FromOffset(size, size), Position = pos or udim2New(), BorderSizePixel = 0, Parent = parent })
	bind(logo, "BackgroundColor3", "Accent")
	accentGradient(logo, 45)
	round(logo, min(radius, 6))
	local t = label(logo, letter, { Font = BOLD, Size = textSize or floor(size * 0.54), AlignX = Enum.TextXAlignment.Center, Role = false })
	reg(function(tt) tween(t, { TextColor3 = onAccent() }, tt) end, t)
	logoImage(logo, image, t, radius)
	return logo, t
end

--------------------------------------------------------------------------------
-- Subtle Holiday Header Trim: delicate fairy lights + frosted snow cap
--------------------------------------------------------------------------------
local function buildHolidayTrim(holder, top, W, TOP_H)
	-- Frosted snow-cap edge along top border
	local snowCap = make("Frame", {
		Name = "SnowCap", Size = udim2New(1, -24, 0, 2), AnchorPoint = Vector2.new(0.5, 0),
		Position = udim2New(0.5, 0, 0, -1), BackgroundColor3 = c(236, 246, 255),
		BackgroundTransparency = 0.25, BorderSizePixel = 0, ZIndex = 4, Parent = holder,
	})
	pill(snowCap)
	make("UIGradient", {
		Transparency = NumberSequence.new({ kp(0, 1), kp(0.18, 0.25), kp(0.5, 0), kp(0.82, 0.25), kp(1, 1) }),
		Parent = snowCap,
	})

	-- Delicate architectural fairy light string tucked just under the top edge
	local lightsBar = make("Frame", {
		Name = "FairyLights", Size = udim2New(1, -28, 0, 12), AnchorPoint = Vector2.new(0.5, 0),
		Position = udim2New(0.5, 0, 0, 0), BackgroundTransparency = 1, ZIndex = 4, Parent = top,
	})
	local wire = make("Frame", {
		Size = udim2New(1, 0, 0, 1), Position = udim2FromOffset(0, 1),
		BackgroundColor3 = c(64, 92, 78), BackgroundTransparency = 0.65, BorderSizePixel = 0, Parent = lightsBar,
	})
	local bulbPalette = { c(238, 86, 92), c(246, 206, 122), c(110, 212, 152), c(216, 238, 255) }
	local bulbCount = IsMobile and 9 or 14
	local bulbs = {}
	for i = 1, bulbCount do
		local tNorm = (i - 0.5) / bulbCount
		local col = bulbPalette[(i - 1) % #bulbPalette + 1]
		local sag = sin(tNorm * pi * 3) * 1.5
		local dropY = floor(2 + abs(sag))
		local halo = make("Frame", {
			Size = udim2FromOffset(10, 10), AnchorPoint = Vector2.new(0.5, 0.5),
			Position = udim2New(tNorm, 0, 0, dropY + 2), BackgroundColor3 = col,
			BackgroundTransparency = 0.88, BorderSizePixel = 0, Parent = lightsBar,
		})
		pill(halo)
		local bulb = make("Frame", {
			Size = udim2FromOffset(3.5, 4.5), AnchorPoint = Vector2.new(0.5, 0),
			Position = udim2New(tNorm, 0, 0, dropY), BackgroundColor3 = col,
			BackgroundTransparency = 0.15, BorderSizePixel = 0, ZIndex = 2, Parent = lightsBar,
		})
		pill(bulb)
		bulbs[i] = { b = bulb, h = halo, ph = i * 0.85 }
	end

	return {
		update = function(clock, showLights, showSnow)
			snowCap.Visible = showSnow
			lightsBar.Visible = showLights
			wire.Visible = showLights
			if not showLights then return end
			for i = 1, #bulbs do
				local bl = bulbs[i]
				local tw = 0.5 + 0.5 * sin(clock * 2.1 + bl.ph)
				bl.b.BackgroundTransparency = 0.08 + (1 - tw) * 0.34
				bl.h.BackgroundTransparency = 0.82 + (1 - tw) * 0.14
			end
		end,
	}
end

--------------------------------------------------------------------------------
-- Subtle Corner Watermark (replaces noisy bouncing logo)
--------------------------------------------------------------------------------
local VBgStyles = { "Minimal Corner", "Corner Float", "Corner Bounce", "Dual Corners" }
Lib.VBgStyles = VBgStyles

local function buildVersikBackground(body, sideW, TOP_H)
	local layer = make("Frame", {
		Name = "VersikBackdrop",
		Size = udim2New(1, -sideW, 1, -TOP_H),
		Position = udim2FromOffset(sideW, TOP_H),
		BackgroundTransparency = 1,
		ClipsDescendants = true,
		ZIndex = 0,
		Parent = body,
	})

	local state = { parts = {}, grads = {}, items = {}, bx = 0.84, by = 0.78, vx = 0.075, vy = 0.055 }

	local function clearParts()
		layer:ClearAllChildren()
		table.clear(state.parts)
		table.clear(state.grads)
		table.clear(state.items)
	end

	local function addPart(inst, baseTrans, prop)
		prop = prop or "BackgroundTransparency"
		table.insert(state.parts, { inst = inst, base = baseTrans, prop = prop })
		return inst
	end

	local function makeVNode(xScale, yScale, sz, baseT, swapGrad)
		local holderF = make("Frame", {
			Size = udim2FromOffset(sz, sz), AnchorPoint = Vector2.new(0.5, 0.5),
			Position = udim2FromScale(xScale, yScale), BackgroundTransparency = 1, ZIndex = 0, Parent = layer,
		})
		local sc = make("UIScale", { Scale = 1, Parent = holderF })
		local mainV = make("TextLabel", {
			Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "V",
			Font = Enum.Font.GothamBlack, TextSize = floor(sz * 0.82), TextColor3 = WHITE, ZIndex = 0, Parent = holderF,
		})
		local mg = make("UIGradient", { Rotation = 45, Parent = mainV })
		table.insert(state.grads, { g = mg, swap = swapGrad })
		addPart(mainV, baseT, "TextTransparency")
		local item = { f = holderF, sc = sc, mainV = mainV, grad = mg, x0 = xScale, y0 = yScale }
		table.insert(state.items, item)
		return item
	end

	function state.rebuild()
		clearParts()
		if not UI.look.vBg then
			layer.Visible = false
			return
		end
		layer.Visible = true
		if not table.find(VBgStyles, UI.look.vBgStyle) then UI.look.vBgStyle = "Minimal Corner" end
		local style = UI.look.vBgStyle
		local u = IsMobile and 0.76 or 1
		if style == "Corner Float" then
			makeVNode(0.85, 0.78, floor(135 * u), 0.84, false)
		elseif style == "Corner Bounce" then
			state.bx, state.by = 0.82, 0.74
			makeVNode(state.bx, state.by, floor(120 * u), 0.82, false)
		elseif style == "Dual Corners" then
			makeVNode(0.86, 0.78, floor(125 * u), 0.84, false)
			makeVNode(0.14, 0.22, floor(96 * u), 0.88, true)
		else
			makeVNode(0.88, 0.81, floor(110 * u), 0.88, false)
		end
		state.paint()
		state.applyOpacity(0)
	end

	function state.paint()
		local a1, a2 = C("Accent"), C("Accent2")
		for _, item in ipairs(state.grads) do
			if item.g.Parent then
				item.g.Color = item.swap and ColorSequence.new(a2, a1) or ColorSequence.new(a1, a2)
			end
		end
	end

	function state.applyOpacity(pulse)
		local mult = clamp(UI.look.vBgOpacity + (pulse or 0), 0, 1)
		for _, p in ipairs(state.parts) do
			if p.inst.Parent then
				local alpha = (1 - p.base) * mult
				p.inst[p.prop] = clamp(1 - alpha, 0, 1)
			end
		end
	end

	function state.step(dt, clock)
		if not UI.look.vBg or not layer.Visible then return end
		if not UI.look.vBgAnim then return end
		local style = UI.look.vBgStyle
		state.applyOpacity(sin(clock * 1.4) * 0.04)
		for idx, it in ipairs(state.items) do
			if it.f.Parent then
				local ph = (idx - 1) * 2.2
				it.grad.Rotation = (clock * 28 + idx * 60) % 360
				if style == "Corner Bounce" and idx == 1 then
					state.bx += state.vx * dt
					state.by += state.vy * dt
					if state.bx > 0.88 then state.bx = 0.88; state.vx = -abs(state.vx)
					elseif state.bx < 0.12 then state.bx = 0.12; state.vx = abs(state.vx) end
					if state.by > 0.82 then state.by = 0.82; state.vy = -abs(state.vy)
					elseif state.by < 0.18 then state.by = 0.18; state.vy = abs(state.vy) end
					it.f.Position = udim2FromScale(state.bx, state.by)
				else
					it.f.Position = udim2FromScale(it.x0 + sin(clock * 0.9 + ph) * 0.025, it.y0 + cos(clock * 1.1 + ph) * 0.028)
					it.f.Rotation = sin(clock * 0.9 + ph) * 5
				end
			end
		end
	end

	reg(function() state.paint() end, layer)
	state.rebuild()
	return state
end

--------------------------------------------------------------------------------
-- Section Elements
--------------------------------------------------------------------------------
local Section = {}
Section.__index = Section

local ROW_H = IsMobile and 32 or 30
local ROW_DESC_H = IsMobile and 42 or 40

local function indexItem(sec, f, name)
	if sec and sec.Tab then
		table.insert(sec.Tab.items, { f = f, name = string.lower(tostring(name or "")), sec = sec })
	end
end

function Section:AddLabel(text)
	local l = label(self.Frame, text, { Size = 11, Role = "SubText", Box = udim2New(1, 0, 0, 16) })
	l.LayoutOrder = nextOrder(self.Frame)
	l.TextWrapped = true
	l.AutomaticSize = Enum.AutomaticSize.Y
	indexItem(self, l, text)
	return l
end

function Section:AddCard(o)
	o = o or {}
	local f = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BorderSizePixel = 0, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	bind(f, "BackgroundColor3", "Element")
	registerGlass(f, 0.95)
	round(f, 5)
	local st = outline(f, "Stroke")
	st.Transparency = 0.56
	local bar = make("Frame", { Size = udim2New(0, 2, 1, -14), Position = udim2FromOffset(8, 7), BorderSizePixel = 0, Parent = f })
	pill(bar)
	if o.Color then bar.BackgroundColor3 = o.Color else bind(bar, "BackgroundColor3", "Accent") end
	local inner = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = f })
	make("UIPadding", { PaddingTop = UDim.new(0, 7), PaddingBottom = UDim.new(0, 8), PaddingLeft = UDim.new(0, 16), PaddingRight = UDim.new(0, 10), Parent = inner })
	make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = inner })
	local title = label(inner, o.Title or "", { Font = BOLD, Size = 12, Box = udim2New(1, 0, 0, 16) })
	title.LayoutOrder = 1
	local body = label(inner, o.Body or o.Content or "", { Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y })
	body.LayoutOrder = 2
	indexItem(self, f, (o.Title or "") .. " " .. (o.Body or o.Content or ""))
	return { SetBody = function(t) body.Text = t end, SetTitle = function(t) title.Text = t end }
end

function Section:AddParagraph(o)
	o = o or {}
	return self:AddCard({ Title = o.Title, Body = o.Content or o.Body, Color = o.Color })
end

function Section:AddProfile(o)
	o = o or {}
	local username, roleText, badgeText, col = o.Username or "User", o.Role or "Contributor", o.Badge or "TEAM", o.Color
	local f = card(self.Frame, 46)
	local bar = make("Frame", { Size = udim2New(0, 2, 1, -14), Position = udim2FromOffset(8, 7), BorderSizePixel = 0, Parent = f })
	pill(bar)
	if col then bar.BackgroundColor3 = col else bind(bar, "BackgroundColor3", "Accent") end
	local nameL = label(f, "@" .. username, { Font = BOLD, Size = 12, Box = udim2New(1, -100, 0, 16), Pos = udim2FromOffset(16, 7) })
	nameL.TextTruncate = Enum.TextTruncate.AtEnd
	local roleL = label(f, roleText, { Size = 11, Role = "SubText", Box = udim2New(1, -24, 0, 14), Pos = udim2FromOffset(16, 24) })
	roleL.TextTruncate = Enum.TextTruncate.AtEnd
	local badge = make("Frame", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 17), AnchorPoint = Vector2.new(1, 0), Position = udim2New(1, -10, 0, 8), BorderSizePixel = 0, BackgroundTransparency = 0.85, Parent = f })
	if col then badge.BackgroundColor3 = col else bind(badge, "BackgroundColor3", "Accent") end
	round(badge, 4)
	make("UIPadding", { PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6), Parent = badge })
	local bl = label(badge, badgeText, { Font = BOLD, Size = 9, AlignX = Enum.TextXAlignment.Center, Box = udim2FromOffset(0, 17), Auto = Enum.AutomaticSize.X, Role = col and false or "Accent" })
	if col then bl.TextColor3 = col end
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.MouseButton1Click:Connect(function()
		ripple(f)
		local copy = setclipboard or toclipboard or (Clipboard and Clipboard.set)
		if typeof(copy) == "function" then
			pcall(copy, username)
			if Registry.window then Registry.window:Notify("Copied", "@" .. username .. " copied to clipboard", 2.4, "Success") end
		end
	end)
	indexItem(self, f, username .. " " .. roleText .. " " .. badgeText)
	return f
end

function Section:AddDivider(text)
	local f = make("Frame", { Size = udim2New(1, 0, 0, text and 16 or 6), BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	local function line(size, pos)
		local l = make("Frame", { Size = size, Position = pos, AnchorPoint = Vector2.new(0, 0.5), BorderSizePixel = 0, BackgroundTransparency = 0.45, Parent = f })
		bind(l, "BackgroundColor3", "Stroke")
		return l
	end
	if text then
		label(f, string.upper(text), { Font = BOLD, Size = 9, Role = "SubText", AlignX = Enum.TextXAlignment.Center })
		line(udim2New(0.28, 0, 0, 1), udim2New(0, 0, 0.5, 0))
		line(udim2New(0.28, 0, 0, 1), udim2New(0.72, 0, 0.5, 0))
	else
		line(udim2New(1, 0, 0, 1), udim2New(0, 0, 0.5, 0))
	end
	indexItem(self, f, text)
	return f
end

function Section:AddButton(o)
	local f = card(self.Frame, o.Desc and ROW_DESC_H or ROW_H)
	label(f, o.Name, { Box = udim2New(1, -40, 0, 16), Pos = udim2FromOffset(10, o.Desc and 5 or floor((ROW_H - 16) / 2)) })
	if o.Desc then label(f, o.Desc, { Box = udim2New(1, -40, 0, 13), Pos = udim2FromOffset(10, 22), Size = 10, Role = "SubText" }) end
	local arrow = label(f, "›", { Font = BOLD, Size = 15, Role = "SubText", AlignX = Enum.TextXAlignment.Center, Box = udim2FromOffset(18, 18), Pos = udim2New(1, -24, 0.5, -9) })
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.MouseEnter:Connect(function() tween(arrow, { TextColor3 = C("Accent"), Position = udim2New(1, -21, 0.5, -9) }, FAST) end)
	hit.MouseLeave:Connect(function() tween(arrow, { TextColor3 = C("SubText"), Position = udim2New(1, -24, 0.5, -9) }, FAST) end)
	hit.MouseButton1Click:Connect(function()
		ripple(f)
		tween(arrow, { Position = udim2New(1, -18, 0.5, -9) }, MICRO)
		task.delay(0.09, function() if arrow.Parent then tween(arrow, { Position = udim2New(1, -21, 0.5, -9) }, SETTLE) end end)
		if o.Callback then task.spawn(o.Callback) end
	end)
	indexItem(self, f, (o.Name or "") .. " " .. (o.Desc or ""))
	return { Fire = function() if o.Callback then task.spawn(o.Callback) end end }
end

function Section:AddToggle(o)
	local state = o.Default == true
	local f = card(self.Frame, o.Desc and ROW_DESC_H or ROW_H)
	local ind = make("Frame", { Size = udim2FromOffset(2, state and 14 or 0), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 0, 0.5, 0), BorderSizePixel = 0, ZIndex = 2, Parent = f })
	pill(ind)
	bind(ind, "BackgroundColor3", "Accent")
	label(f, o.Name, { Box = udim2New(1, -58, 0, 16), Pos = udim2FromOffset(10, o.Desc and 5 or floor((ROW_H - 16) / 2)) })
	if o.Desc then label(f, o.Desc, { Box = udim2New(1, -58, 0, 13), Pos = udim2FromOffset(10, 22), Size = 10, Role = "SubText" }) end
	local trackF = make("Frame", { Size = udim2FromOffset(34, 17), Position = udim2New(1, -44, 0.5, -8.5), BorderSizePixel = 0, Parent = f })
	pill(trackF)
	local trackGrad = make("UIGradient", { Rotation = 0, Enabled = state, Parent = trackF })
	local knob = make("Frame", {
		Size = udim2FromOffset(13, 13), AnchorPoint = Vector2.new(0, 0.5), BorderSizePixel = 0, BackgroundColor3 = c(248, 248, 250),
		Position = state and udim2New(0, 19, 0.5, 0) or udim2New(0, 2, 0.5, 0), ZIndex = 2, Parent = trackF,
	})
	pill(knob)

	local function paint(t)
		trackGrad.Enabled = state
		if state then trackGrad.Color = ColorSequence.new(C("Accent"), C("Accent"):Lerp(C("Accent2"), 0.42)) end
		tween(trackF, { BackgroundColor3 = state and WHITE or C("Stroke") }, t)
		tween(knob, { BackgroundColor3 = state and onAccent() or c(222, 226, 228) }, t)
		tween(ind, { Size = udim2FromOffset(2, state and (o.Desc and 20 or 14) or 0) }, t)
	end
	reg(paint, f)

	local obj = {}
	function obj.Set(v, silent)
		state = v and true or false
		paint(FAST)
		tween(knob, { Size = udim2FromOffset(16, 12), Position = state and udim2New(0, 16, 0.5, 0) or udim2New(0, 2, 0.5, 0) }, MICRO)
		task.delay(0.08, function()
			if knob.Parent then
				tween(knob, { Size = udim2FromOffset(13, 13), Position = state and udim2New(0, 19, 0.5, 0) or udim2New(0, 2, 0.5, 0) }, PRESS)
			end
		end)
		if not silent and o.Callback then task.spawn(o.Callback, state) end
	end
	function obj.Get() return state end

	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.MouseButton1Click:Connect(function() ripple(f); obj.Set(not state) end)
	indexItem(self, f, (o.Name or "") .. " " .. (o.Desc or ""))
	return obj
end

function Section:AddSlider(o)
	local minV, maxV, step = o.Min or 0, o.Max or 100, o.Step or 1
	if maxV <= minV then maxV = minV + 1 end
	local value = clamp(o.Default or minV, minV, maxV)
	local f = card(self.Frame, IsMobile and 46 or 44)
	f.ClipsDescendants = false
	label(f, o.Name, { Box = udim2New(1, -80, 0, 16), Pos = udim2FromOffset(10, 5) })
	local val = make("TextBox", {
		Size = udim2FromOffset(50, 16), Position = udim2New(1, -60, 0, 5), Text = "", Font = FONT, TextSize = 11,
		ClearTextOnFocus = false, BorderSizePixel = 0, Parent = f,
	})
	bind(val, "BackgroundColor3", "Background")
	bind(val, "TextColor3", "SubText")
	round(val, 4)
	local vs = outline(val, "Stroke")
	vs.Transparency = 0.55
	local tr = make("Frame", { Size = udim2New(1, -20, 0, IsMobile and 5 or 4), Position = udim2FromOffset(10, 31), BorderSizePixel = 0, Parent = f })
	pill(tr)
	bind(tr, "BackgroundColor3", "Stroke")
	local fill = make("Frame", { Size = udim2FromScale(0, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = tr })
	pill(fill)
	accentGradient(fill, 0)
	local kSz = IsMobile and 14 or 11
	local knob = make("Frame", { Size = udim2FromOffset(kSz, kSz), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(1, 0.5), BorderSizePixel = 0, BackgroundColor3 = WHITE, ZIndex = 2, Parent = fill })
	pill(knob)
	outline(knob, "Accent", 1.5)
	local knobScale = make("UIScale", { Scale = 1, Parent = knob })

	local obj = {}
	local function render(instant)
		local pct = (value - minV) / (maxV - minV)
		if instant then fill.Size = udim2FromScale(pct, 1) else tween(fill, { Size = udim2FromScale(pct, 1) }, MICRO) end
		if not val:IsFocused() then val.Text = string.format("%g", value) .. (o.Suffix or "") end
	end
	function obj.Set(v, silent)
		v = clamp(floor((v - minV) / step + 0.5) * step + minV, minV, maxV)
		value = tonumber(string.format("%.4f", v))
		render(false)
		if not silent and o.Callback then o.Callback(value) end
	end
	function obj.Get() return value end
	render(true)

	val.Focused:Connect(function()
		tween(vs, { Color = C("Accent"), Transparency = 0.1 })
		tween(val, { TextColor3 = C("Text") })
		val.Text = string.format("%g", value)
	end)
	val.FocusLost:Connect(function()
		tween(vs, { Color = C("Stroke"), Transparency = 0.55 })
		tween(val, { TextColor3 = C("SubText") })
		local n = tonumber((val.Text:match("%-?[%d%.]+")))
		if n then obj.Set(n) end
		val.Text = string.format("%g", value) .. (o.Suffix or "")
	end)

	-- Lazy drag listeners (zero idle connections!)
	local dragging = false
	local moveCon, endCon
	local function stopDrag()
		dragging = false
		tween(knobScale, { Scale = 1 }, SETTLE)
		if moveCon then moveCon:Disconnect(); moveCon = nil end
		if endCon then endCon:Disconnect(); endCon = nil end
	end
	local function fromX(x)
		local a = clamp((x - tr.AbsolutePosition.X) / max(1, tr.AbsoluteSize.X), 0, 1)
		obj.Set(minV + (maxV - minV) * a)
	end
	local hit = make("TextButton", { Size = udim2New(1, 0, 0, 24), Position = udim2FromOffset(0, 21), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.MouseEnter:Connect(function() tween(knobScale, { Scale = 1.15 }, FAST) end)
	hit.MouseLeave:Connect(function() if not dragging then tween(knobScale, { Scale = 1 }, FAST) end end)
	hit.InputBegan:Connect(function(i)
		if not isPress(i) then return end
		stopDrag()
		dragging = true
		tween(knobScale, { Scale = 1.25 }, PRESS)
		fromX(i.Position.X)
		moveCon = UserInputService.InputChanged:Connect(function(ev)
			if ev.UserInputType == Enum.UserInputType.MouseMovement or ev.UserInputType == Enum.UserInputType.Touch then
				fromX(ev.Position.X)
			end
		end)
		endCon = UserInputService.InputEnded:Connect(function(ev)
			if isPress(ev) then stopDrag() end
		end)
		table.insert(conns, moveCon)
		table.insert(conns, endCon)
	end)
	indexItem(self, f, o.Name)
	return obj
end

function Section:AddDropdown(o)
	local options = o.Options or {}
	local multi = o.Multi == true
	local current
	if multi then
		current = {}
		if type(o.Default) == "table" then for _, v in ipairs(o.Default) do current[v] = true end end
	else
		current = o.Default
		if current == nil then current = options[1] end
	end
	local open = false
	local obj = {}

	local container = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = container })

	local head = card(container, ROW_H)
	head.LayoutOrder = 1
	if o.Name then label(head, o.Name, { Box = udim2New(0.5, -10, 1, 0), Pos = udim2FromOffset(10, 0) }) end
	local valLabel = label(head, "", {
		Box = o.Name and udim2New(0.5, -32, 1, 0) or udim2New(1, -44, 1, 0),
		Pos = o.Name and udim2New(0.5, 0, 0, 0) or udim2FromOffset(10, 0),
		AlignX = o.Name and Enum.TextXAlignment.Right or Enum.TextXAlignment.Left, Role = "SubText", Size = 11,
	})
	valLabel.TextTruncate = Enum.TextTruncate.AtEnd
	local chev = label(head, "›", { Box = udim2FromOffset(18, ROW_H), Pos = udim2New(1, -24, 0, 0), AlignX = Enum.TextXAlignment.Center, Font = BOLD, Role = "SubText", Size = 14 })
	chev.Rotation = 90
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = head })
	hover(hit, head)

	local searchable = o.Search == true
	local panel = make("Frame", { Size = udim2New(1, 0, 0, 0), Visible = false, BorderSizePixel = 0, ClipsDescendants = true, LayoutOrder = 2, Parent = container })
	bind(panel, "BackgroundColor3", "Surface")
	local ps = outline(panel, "Stroke")
	ps.Transparency = 0.45
	round(panel, 5)

	local box
	if searchable then
		box = make("TextBox", {
			Size = udim2New(1, -12, 0, 24), Position = udim2FromOffset(6, 6), Text = "", PlaceholderText = "Filter...",
			ClearTextOnFocus = false, Font = FONT, TextSize = 11, BorderSizePixel = 0, TextXAlignment = Enum.TextXAlignment.Left, Parent = panel,
		})
		make("UIPadding", { PaddingLeft = UDim.new(0, 8), Parent = box })
		bind(box, "BackgroundColor3", "Background")
		bind(box, "TextColor3", "Text")
		bind(box, "PlaceholderColor3", "SubText")
		round(box, 4)
		local bs = outline(box, "Stroke")
		bs.Transparency = 0.5
		box.Focused:Connect(function() tween(bs, { Color = C("Accent"), Transparency = 0.1 }) end)
		box.FocusLost:Connect(function() tween(bs, { Color = C("Stroke"), Transparency = 0.5 }) end)
	end

	local list = make("ScrollingFrame", {
		Size = udim2New(1, -12, 0, 0), Position = udim2FromOffset(6, 6), BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 2, CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = panel,
	})
	bind(list, "ScrollBarImageColor3", "Stroke")
	make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = list })

	local function dims()
		local listH = min(max(#options, 1) * 24 + 4, 138)
		local top = searchable and 35 or 6
		return listH, top, top + listH + 6
	end
	local function isSel(opt) return multi and (current[opt] == true) or (opt == current) end
	local function listOut()
		if not multi then return current end
		local t = {}
		for _, opt in ipairs(options) do if current[opt] then table.insert(t, opt) end end
		return t
	end
	local function display()
		if multi then
			local t = listOut()
			for i, v in ipairs(t) do t[i] = tostring(v) end
			return #t > 0 and table.concat(t, ", ") or "None"
		end
		return current ~= nil and tostring(current) or "None"
	end

	local rowsD = {}
	local function paintRow(r, t)
		local sel = isSel(r.opt)
		r.bar.BackgroundColor3 = C("Accent")
		tween(r.b, { BackgroundTransparency = sel and 0.88 or (r.hov and 0.48 or 1), BackgroundColor3 = sel and C("Accent") or C("Hover") }, t)
		tween(r.l, { TextColor3 = sel and C("Text") or (r.hov and C("Text") or C("SubText")), Position = udim2FromOffset((sel or r.hov) and 13 or 10, 0) }, t)
		tween(r.bar, { BackgroundTransparency = sel and 0 or 1, Size = udim2FromOffset(2, sel and 12 or 0) }, t)
	end

	local setOpen
	local function render()
		for _, r in ipairs(rowsD) do r.b:Destroy() end
		table.clear(rowsD)
		local q = box and box.Text:lower() or ""
		for i, opt in ipairs(options) do
			local s = tostring(opt)
			if q == "" or s:lower():find(q, 1, true) then
				local b = make("TextButton", { Size = udim2New(1, 0, 0, 22), Text = "", AutoButtonColor = false, BorderSizePixel = 0, BackgroundTransparency = 1, LayoutOrder = i, Parent = list })
				make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = b })
				local bar = make("Frame", { Size = udim2FromOffset(2, 0), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 4, 0.5, 0), BorderSizePixel = 0, BackgroundTransparency = 1, Parent = b })
				pill(bar)
				local l = make("TextLabel", {
					Size = udim2New(1, -16, 1, 0), Position = udim2FromOffset(10, 0), BackgroundTransparency = 1, Text = s,
					Font = FONT, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, Parent = b,
				})
				local r = { b = b, l = l, bar = bar, opt = opt, hov = false }
				table.insert(rowsD, r)
				paintRow(r, false)
				b.MouseEnter:Connect(function() r.hov = true; paintRow(r, FAST) end)
				b.MouseLeave:Connect(function() r.hov = false; paintRow(r, FAST) end)
				b.MouseButton1Click:Connect(function()
					if multi then
						current[opt] = (not current[opt]) or nil
						obj._changed()
						for _, rr in ipairs(rowsD) do paintRow(rr, FAST) end
					else
						obj.Set(opt)
						setOpen(false)
					end
				end)
			end
		end
	end

	function setOpen(v)
		open = v
		tween(chev, { Rotation = v and -90 or 90, TextColor3 = v and C("Accent") or C("SubText") }, SETTLE)
		local listH, top, fullH = dims()
		list.Size = udim2New(1, -12, 0, listH)
		list.Position = udim2FromOffset(6, top)
		if v then
			render()
			panel.Visible = true
			panel.Size = udim2New(1, 0, 0, 0)
			tween(panel, { Size = udim2New(1, 0, 0, fullH) }, PANEL)
		else
			tween(panel, { Size = udim2New(1, 0, 0, 0) }, FAST)
			task.delay(0.15, function() if not open and panel.Parent then panel.Visible = false end end)
		end
	end

	function obj._changed(silent)
		valLabel.Text = display()
		if not silent and o.Callback then task.spawn(o.Callback, listOut()) end
	end
	function obj.Set(v, silent)
		if multi then
			current = {}
			if type(v) == "table" then for _, x in ipairs(v) do current[x] = true end end
		else
			current = v
		end
		if open then for _, r in ipairs(rowsD) do paintRow(r, FAST) end end
		obj._changed(silent)
	end
	function obj.Get() return listOut() end
	function obj.Refresh(newOpts, keep)
		options = newOpts or {}
		if not keep then
			if multi then current = {} else current = options[1] end
		elseif not multi and current ~= nil and not table.find(options, current) then
			current = options[1]
		end
		obj._changed(true)
		if open then
			render()
			local listH, top, fullH = dims()
			list.Size = udim2New(1, -12, 0, listH)
			list.Position = udim2FromOffset(6, top)
			tween(panel, { Size = udim2New(1, 0, 0, fullH) }, SLOW)
		end
	end
	obj._changed(true)

	if box then box:GetPropertyChangedSignal("Text"):Connect(function() if open then render() end end) end
	reg(function(t) if open then for _, r in ipairs(rowsD) do if r.b.Parent then paintRow(r, t) end end end end, container)
	hit.MouseButton1Click:Connect(function() ripple(head); setOpen(not open) end)
	indexItem(self, container, o.Name)
	return obj
end

function Section:AddColorPicker(o)
	local h, s, v = (o.Default or WHITE):ToHSV()
	local open = false
	local obj = {}
	local PH = 148

	local container = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = container })

	local head = card(container, ROW_H)
	head.LayoutOrder = 1
	label(head, o.Name, { Box = udim2New(1, -96, 1, 0), Pos = udim2FromOffset(10, 0) })
	local hexPreview = label(head, "", { Box = udim2FromOffset(54, ROW_H), Pos = udim2New(1, -92, 0, 0), AlignX = Enum.TextXAlignment.Right, Role = "SubText", Size = 10 })
	local swatch = make("Frame", { Size = udim2FromOffset(24, 15), Position = udim2New(1, -34, 0.5, -7.5), BorderSizePixel = 0, BackgroundColor3 = Color3.fromHSV(h, s, v), Parent = head })
	round(swatch, 4)
	outline(swatch, "Stroke")
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = head })
	hover(hit, head)

	local panel = make("Frame", { Size = udim2New(1, 0, 0, PH), Visible = false, BorderSizePixel = 0, ClipsDescendants = true, LayoutOrder = 2, Parent = container })
	bind(panel, "BackgroundColor3", "Surface")
	local ps = outline(panel, "Stroke")
	ps.Transparency = 0.45
	round(panel, 5)

	local sv = make("Frame", { Size = udim2New(1, -40, 0, 102), Position = udim2FromOffset(7, 7), BorderSizePixel = 0, BackgroundColor3 = Color3.fromHSV(h, 1, 1), Parent = panel })
	make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = sv })
	make("Frame", { Size = udim2FromScale(1, 1), BorderSizePixel = 0, BackgroundColor3 = WHITE, Parent = sv }, { make("UICorner", { CornerRadius = UDim.new(0, 4) }), make("UIGradient", { Transparency = NumberSequence.new(0, 1) }) })
	make("Frame", { Size = udim2FromScale(1, 1), BorderSizePixel = 0, BackgroundColor3 = c(0, 0, 0), Parent = sv }, { make("UICorner", { CornerRadius = UDim.new(0, 4) }), make("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0) }) })
	local svCursor = make("Frame", { Size = udim2FromOffset(10, 10), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 3, Parent = sv })
	pill(svCursor)
	make("UIStroke", { Color = WHITE, Thickness = 1.5, Parent = svCursor })

	local hue = make("Frame", { Size = udim2FromOffset(16, 102), Position = udim2New(1, -23, 0, 7), BorderSizePixel = 0, BackgroundColor3 = WHITE, Parent = panel })
	make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = hue })
	make("UIGradient", {
		Rotation = 90,
		Color = ColorSequence.new({
			ckp(0, c(255, 0, 0)), ckp(0.17, c(255, 255, 0)), ckp(0.33, c(0, 255, 0)), ckp(0.5, c(0, 255, 255)),
			ckp(0.67, c(0, 0, 255)), ckp(0.83, c(255, 0, 255)), ckp(1, c(255, 0, 0)),
		}),
		Parent = hue,
	})
	local hueCursor = make("Frame", { Size = udim2New(1, 4, 0, 3), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = hue })
	make("UICorner", { CornerRadius = UDim.new(0, 2), Parent = hueCursor })
	make("UIStroke", { Color = c(0, 0, 0), Thickness = 1, Transparency = 0.4, Parent = hueCursor })

	local hex = make("TextBox", {
		Size = udim2New(1, -14, 0, 22), Position = udim2FromOffset(7, 117), Text = "", PlaceholderText = "#FFFFFF",
		ClearTextOnFocus = false, Font = FONT, TextSize = 11, BorderSizePixel = 0, Parent = panel,
	})
	bind(hex, "BackgroundColor3", "Background")
	bind(hex, "TextColor3", "Text")
	bind(hex, "PlaceholderColor3", "SubText")
	round(hex, 4)
	local hs = outline(hex, "Stroke")
	hs.Transparency = 0.5

	local function apply(silent)
		local col = Color3.fromHSV(h, s, v)
		local hx = "#" .. string.upper(col:ToHex())
		swatch.BackgroundColor3 = col
		hexPreview.Text = hx
		sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
		svCursor.Position = udim2FromScale(s, 1 - v)
		hueCursor.Position = udim2FromScale(0.5, h)
		if not hex:IsFocused() then hex.Text = hx end
		if not silent and o.Callback then o.Callback(col) end
	end
	apply(true)

	hex.Focused:Connect(function() tween(hs, { Color = C("Accent"), Transparency = 0.1 }) end)
	hex.FocusLost:Connect(function()
		tween(hs, { Color = C("Stroke"), Transparency = 0.5 })
		local txt = hex.Text:gsub("#", ""):gsub("%s", "")
		local ok, col = pcall(Color3.fromHex, txt)
		if ok and col and #txt == 6 then h, s, v = col:ToHSV(); apply() else apply(true) end
	end)

	-- Lazy drag listeners for SV square & Hue bar
	local moveCon, endCon
	local function stopDrag()
		if moveCon then moveCon:Disconnect(); moveCon = nil end
		if endCon then endCon:Disconnect(); endCon = nil end
	end
	local function updSV(pos)
		s = clamp((pos.X - sv.AbsolutePosition.X) / max(1, sv.AbsoluteSize.X), 0, 1)
		v = 1 - clamp((pos.Y - sv.AbsolutePosition.Y) / max(1, sv.AbsoluteSize.Y), 0, 1)
		apply()
	end
	local function updH(pos)
		h = clamp((pos.Y - hue.AbsolutePosition.Y) / max(1, hue.AbsoluteSize.Y), 0, 0.999)
		apply()
	end
	local function startPickerDrag(mode, startPos)
		stopDrag()
		if mode == "sv" then updSV(startPos) else updH(startPos) end
		moveCon = UserInputService.InputChanged:Connect(function(ev)
			if ev.UserInputType ~= Enum.UserInputType.MouseMovement and ev.UserInputType ~= Enum.UserInputType.Touch then return end
			if mode == "sv" then updSV(ev.Position) else updH(ev.Position) end
		end)
		endCon = UserInputService.InputEnded:Connect(function(ev)
			if isPress(ev) then stopDrag() end
		end)
		table.insert(conns, moveCon)
		table.insert(conns, endCon)
	end
	sv.InputBegan:Connect(function(i) if isPress(i) then startPickerDrag("sv", i.Position) end end)
	hue.InputBegan:Connect(function(i) if isPress(i) then startPickerDrag("h", i.Position) end end)

	hit.MouseButton1Click:Connect(function()
		ripple(head)
		open = not open
		if open then
			panel.Visible = true
			panel.Size = udim2New(1, 0, 0, 0)
			tween(panel, { Size = udim2New(1, 0, 0, PH) }, PANEL)
		else
			tween(panel, { Size = udim2New(1, 0, 0, 0) }, FAST)
			task.delay(0.15, function() if not open and panel.Parent then panel.Visible = false end end)
		end
	end)

	function obj.Set(col, silent) h, s, v = col:ToHSV(); apply(silent) end
	function obj.Get() return Color3.fromHSV(h, s, v) end
	indexItem(self, container, o.Name)
	return obj
end

function Section:AddTextbox(o)
	local f = card(self.Frame, ROW_H)
	label(f, o.Name, { Box = udim2New(0.5, -10, 1, 0), Pos = udim2FromOffset(10, 0) })
	local box = make("TextBox", {
		Size = udim2New(0.5, -15, 0, 20), Position = udim2New(0.5, 5, 0.5, -10), Text = o.Default or "", PlaceholderText = o.Placeholder or "",
		ClearTextOnFocus = false, Font = FONT, TextSize = 11, BorderSizePixel = 0, ClipsDescendants = true, Parent = f,
	})
	bind(box, "BackgroundColor3", "Background")
	bind(box, "TextColor3", "Text")
	bind(box, "PlaceholderColor3", "SubText")
	round(box, 4)
	local bs = outline(box, "Stroke")
	bs.Transparency = 0.55
	box.Focused:Connect(function() tween(bs, { Color = C("Accent"), Transparency = 0.1 }) end)
	if o.MaxLength then
		box:GetPropertyChangedSignal("Text"):Connect(function()
			if #box.Text > o.MaxLength then box.Text = box.Text:sub(1, o.MaxLength) end
		end)
	end
	box.FocusLost:Connect(function()
		tween(bs, { Color = C("Stroke"), Transparency = 0.55 })
		if o.Callback then o.Callback(box.Text) end
	end)
	indexItem(self, f, o.Name)
	return { Set = function(t) box.Text = t end, Get = function() return box.Text end }
end

function Section:AddKeybind(o)
	local key = o.Default or Enum.KeyCode.RightShift
	local f = card(self.Frame, ROW_H)
	label(f, o.Name, { Box = udim2New(1, -98, 1, 0), Pos = udim2FromOffset(10, 0) })
	local b = make("TextButton", {
		Size = udim2FromOffset(78, 20), Position = udim2New(1, -88, 0.5, -10), Text = key.Name, Font = FONT, TextSize = 11,
		AutoButtonColor = false, BorderSizePixel = 0, Parent = f,
	})
	bind(b, "BackgroundColor3", "Background")
	bind(b, "TextColor3", "SubText")
	round(b, 4)
	local bs = outline(b, "Stroke")
	bs.Transparency = 0.55
	local listening = false
	b.MouseButton1Click:Connect(function()
		listening = true
		State.Listening = true
		b.Text = "..."
		tween(bs, { Color = C("Accent"), Transparency = 0.1 })
		tween(b, { TextColor3 = C("Text") })
	end)
	connect(UserInputService.InputBegan, function(i)
		if not listening or i.UserInputType ~= Enum.UserInputType.Keyboard then return end
		listening = false
		task.defer(function() State.Listening = false end)
		if i.KeyCode ~= Enum.KeyCode.Escape then
			key = i.KeyCode
			if o.Callback then o.Callback(key) end
		end
		b.Text = key.Name
		tween(bs, { Color = C("Stroke"), Transparency = 0.55 })
		tween(b, { TextColor3 = C("SubText") })
	end)
	indexItem(self, f, o.Name)
	return { Set = function(k) key = k; b.Text = k.Name end, Get = function() return key end }
end

function Section:AddProgress(o)
	o = o or {}
	local maxV = max(0.001, o.Max or 100)
	local value = clamp(o.Default or 0, 0, maxV)
	local f = card(self.Frame, 40)
	label(f, o.Name or "Progress", { Box = udim2New(1, -72, 0, 16), Pos = udim2FromOffset(10, 4) })
	local val = label(f, "", { Box = udim2FromOffset(58, 16), Pos = udim2New(1, -68, 0, 4), AlignX = Enum.TextXAlignment.Right, Role = "SubText", Size = 11 })
	local tr = make("Frame", { Size = udim2New(1, -20, 0, 4), Position = udim2FromOffset(10, 26), BorderSizePixel = 0, Parent = f })
	pill(tr)
	bind(tr, "BackgroundColor3", "Stroke")
	local fill = make("Frame", { Size = udim2FromScale(0, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = tr })
	pill(fill)
	accentGradient(fill, 0)
	local obj = {}
	function obj.Set(x, instant)
		value = clamp(tonumber(x) or 0, 0, maxV)
		if instant then fill.Size = udim2FromScale(value / maxV, 1)
		else tween(fill, { Size = udim2FromScale(value / maxV, 1) }, PANEL) end
		val.Text = (o.Percent ~= false) and (floor(value / maxV * 100 + 0.5) .. "%") or string.format("%g / %g", value, maxV)
	end
	function obj.Get() return value end
	obj.Set(value, true) -- instant on mount (no startup tween!)
	indexItem(self, f, o.Name)
	return obj
end

function Section:AddThemeGallery(o)
	o = o or {}
	local wrap = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	local cols = IsMobile and 2 or 3
	make("UIGridLayout", { CellSize = udim2New(1 / cols, -4, 0, 30), CellPadding = udim2FromOffset(5, 5), SortOrder = Enum.SortOrder.LayoutOrder, Parent = wrap })
	local tiles = {}

	local function paintSelected()
		for name, e in pairs(tiles) do
			if e.st.Parent then
				local sel = name == State.Theme
				e.st.Thickness = sel and 1.5 or 1
				e.st.Color = sel and C("Accent") or e.base
				e.st.Transparency = sel and 0 or 0.45
			end
		end
	end

	local function populate()
		for _, ch in ipairs(wrap:GetChildren()) do
			if ch:IsA("TextButton") then ch:Destroy() end
		end
		table.clear(tiles)
		for i, name in ipairs(ThemeNames) do
			local th = Themes[name]
			if th then
				local t = make("TextButton", { Text = "", AutoButtonColor = false, BackgroundColor3 = th.Surface or c(20, 20, 24), BorderSizePixel = 0, LayoutOrder = i, Parent = wrap })
				make("UICorner", { CornerRadius = UDim.new(0, 5), Parent = t })
				local st = make("UIStroke", { Thickness = 1, Color = th.Stroke or c(60, 60, 70), ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = t })
				local dot = make("Frame", { Size = udim2FromOffset(7, 7), Position = udim2New(0, 7, 0.5, -3.5), BorderSizePixel = 0, BackgroundColor3 = th.Accent or WHITE, Parent = t })
				pill(dot)
				local dot2 = make("Frame", { Size = udim2FromOffset(4, 4), Position = udim2New(0, 12, 0.5, 0), BorderSizePixel = 0, BackgroundColor3 = th.Accent2 or th.Accent or WHITE, Parent = t })
				pill(dot2)
				make("TextLabel", {
					Size = udim2New(1, -22, 1, 0), Position = udim2FromOffset(20, 0), BackgroundTransparency = 1, Text = name,
					Font = FONT, TextSize = 10, TextColor3 = th.Text or WHITE, TextXAlignment = Enum.TextXAlignment.Left,
					TextTruncate = Enum.TextTruncate.AtEnd, Parent = t,
				})
				t.MouseEnter:Connect(function() tween(t, { BackgroundColor3 = th.Hover or th.Element }, FAST) end)
				t.MouseLeave:Connect(function() tween(t, { BackgroundColor3 = th.Surface }, FAST) end)
				t.MouseButton1Click:Connect(function() if o.Callback then o.Callback(name) end end)
				tiles[name] = { st = st, base = th.Stroke or c(60, 60, 70) }
			end
		end
		paintSelected()
	end

	populate()
	reg(paintSelected, wrap)
	table.insert(galleryHooks, function()
		if not wrap.Parent then return false end
		populate()
		return true
	end)
	indexItem(self, wrap, "theme gallery " .. table.concat(ThemeNames, " "))
	return { Frame = wrap, Rebuild = populate }
end

--------------------------------------------------------------------------------
-- Window & Custom Theme Management
--------------------------------------------------------------------------------
function Lib:AddTheme(name, colors, isCustom)
	if type(name) ~= "string" or name == "" or type(colors) ~= "table" then return false end
	if not Themes[name] then table.insert(ThemeNames, name) end
	Themes[name] = colors
	if isCustom and not BuiltInThemes[name] then
		CustomThemes[name] = colors
		saveSoon()
	end
	fireGalleryHooks()
	return true
end

function Lib:RemoveCustomTheme(name)
	if not CustomThemes[name] or BuiltInThemes[name] then return false end
	CustomThemes[name] = nil
	Themes[name] = nil
	local idx = table.find(ThemeNames, name)
	if idx then table.remove(ThemeNames, idx) end
	if State.Theme == name and Registry.window then Registry.window:SetTheme("Winter Noel") end
	fireGalleryHooks()
	saveSoon()
	return true
end

local KindColor = { Success = c(74, 196, 128), Warning = c(232, 184, 78), Error = c(224, 78, 84) }
local KindGlyph = { Info = "i", Success = "✓", Warning = "!", Error = "×" }

local function isCharacterMoving()
	local char = LocalPlayer.Character
	if not char then return false end
	local hum = char:FindFirstChildOfClass("Humanoid")
	if hum and hum.MoveDirection.Magnitude > 0.05 then return true end
	local hrp = char:FindFirstChild("HumanoidRootPart")
	if hrp and hrp:IsA("BasePart") then
		local vel = hrp.AssemblyLinearVelocity
		if (vel.X * vel.X + vel.Z * vel.Z) > 2.25 or abs(vel.Y) > 2.5 then return true end
	end
	return false
end

function Lib:CreateWindow(cfg)
	cfg = cfg or {}
	if cfg.Image == nil or cfg.Image == "" then cfg.Image = LOGO_URL end

	sessionId += 1
	local mySession = sessionId
	currentWindowAlive = true

	-- Thorough cleanup of any prior instance
	for _, con in ipairs(conns) do if con.Connected then con:Disconnect() end end
	table.clear(conns); table.clear(refreshers); table.clear(corners); table.clear(glassList); table.clear(spinners); table.clear(galleryHooks)
	table.clear(logoCallbacks)
	for _, g in ipairs(Registry.extra) do pcall(function() g:Destroy() end) end
	table.clear(Registry.extra)
	table.clear(Registry.built)
	for _, name in ipairs({ "SHub", "SHubFX", "SHubFXTop", "SHubHUD", "VersikUI", "VersikFX", "VersikFXTop", "VersikHUD" }) do
		local existing = PlayerGui:FindFirstChild(name)
		if existing then existing:Destroy() end
	end
	for _, bName in ipairs({ "SHubBlur", "VersikBlur" }) do
		local oldBlur = Lighting:FindFirstChild(bName)
		if oldBlur then oldBlur:Destroy() end
	end

	local L = UI.look
	if L.theme ~= "" and Themes[L.theme] then State.Theme = L.theme
	elseif cfg.Theme and Themes[cfg.Theme] then State.Theme = cfg.Theme end
	State.Opacity = clamp(L.opacity, 0.2, 1)
	State.Rounding = clamp(L.rounding, 0, 2)
	State.Scale = clamp(L.scale, 0.4, 2)
	if L.customAccent and L.accent ~= "" then
		local ok, col = pcall(Color3.fromHex, L.accent)
		if ok and col then State.BaseAccent = col; State.Accent = col end
	else
		State.BaseAccent, State.Accent = nil, nil
	end

	local key = cfg.Key or Enum.KeyCode.RightShift
	local letter = cfg.Letter or "V"
	local title = cfg.Title or "Versik"
	local W, H = IsMobile and 540 or 736, IsMobile and 320 or 442
	local TOP_H = IsMobile and 40 or 44
	local visible, alive, transitioning = true, true, true
	local curMoveFade = 0
	local Window = {}
	local themeHooks = {}

	local function baseScale() return State.Scale * fit(W, H) end

	local gui = make("ScreenGui", { Name = "VersikUI", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 100, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	Window.Gui = gui

	local blur = make("BlurEffect", { Name = "VersikBlur", Size = 0, Enabled = true, Parent = Lighting })
	table.insert(Registry.extra, blur)

	local holder = make("Frame", { Name = "Holder", Size = udim2FromOffset(W, H), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 2, Parent = gui })
	local scaler = make("UIScale", { Scale = baseScale() * 0.96, Parent = holder })

	local glowImg = make("ImageLabel", {
		Name = "Glow", Image = "rbxassetid://6015897843", ImageTransparency = 1, ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(49, 49, 450, 450),
		Size = udim2New(1, 76, 1, 76), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 0, Parent = holder,
	})
	bind(glowImg, "ImageColor3", "Accent")
	local shadow = make("ImageLabel", {
		Name = "Shadow", Image = "rbxassetid://6015897843", ImageColor3 = c(0, 0, 0), ImageTransparency = 1, ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(49, 49, 450, 450),
		Size = udim2New(1, 44, 1, 44), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2New(0.5, 0, 0.5, 6), BackgroundTransparency = 1, ZIndex = 0, Parent = holder,
	})

	local body = make("CanvasGroup", { Name = "Body", Size = udim2FromScale(1, 1), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, GroupTransparency = 1, ZIndex = 1, Parent = holder })
	bind(body, "BackgroundColor3", "Background")
	registerGlass(body, 1)
	round(body, 8)

	local border = make("Frame", { Name = "Border", Size = udim2FromScale(1, 1), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 3, Parent = holder })
	round(border, 8)
	local borderStroke = spinStroke(border, 1.25)
	borderStroke.Transparency = 1

	local wash = make("Frame", { Name = "Wash", Size = udim2FromScale(1, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 0, Parent = body })
	round(wash, 8)
	local washGrad = accentGradient(wash, 35)
	washGrad.Transparency = NumberSequence.new({ kp(0, 0.93), kp(0.45, 0.98), kp(1, 1) })
	wash.Visible = UI.look.glow

	local sideW = IsMobile and 122 or 152
	local vBackdrop = buildVersikBackground(body, sideW, TOP_H)

	local function extras(show, info)
		local mf = show and curMoveFade or 0
		tween(shadow, { ImageTransparency = show and clamp(0.44 + mf * 0.42, 0, 1) or 1 }, info)
		tween(glowImg, { ImageTransparency = (show and UI.look.glow) and clamp(0.89 + mf * 0.1, 0, 1) or 1 }, info)
		tween(borderStroke, { Transparency = show and clamp((UI.look.border and 0.16 or 0.38) + mf * 0.5, 0, 1) or 1 }, info)
		tween(blur, { Size = (show and UI.look.blur) and 10 or 0 }, info)
	end

	local launcher, launchScale
	local function setVisible(v)
		visible = v
		transitioning = true
		if v then
			holder.Visible = true
			launcher.Visible = false
			scaler.Scale = baseScale() * 0.96
			tween(scaler, { Scale = baseScale() }, PANEL)
			tween(body, { GroupTransparency = curMoveFade }, SLOW)
			extras(true, SLOW)
			task.delay(0.26, function()
				if alive and visible then transitioning = false end
			end)
		else
			tween(scaler, { Scale = baseScale() * 0.96 }, FAST)
			tween(body, { GroupTransparency = 1 }, FAST)
			extras(false, FAST)
			task.delay(0.16, function()
				if alive and not visible then
					holder.Visible = false
					launcher.Visible = true
					launchScale.Scale = 0.82
					tween(launchScale, { Scale = 1 }, PRESS)
				end
			end)
		end
	end

	local function destroy()
		if not alive then return end
		alive = false
		if sessionId == mySession then currentWindowAlive = false end
		for _, con in ipairs(conns) do if con.Connected then con:Disconnect() end end
		table.clear(conns)
		table.clear(refreshers); table.clear(corners); table.clear(glassList); table.clear(spinners); table.clear(galleryHooks)
		table.clear(logoCallbacks)
		for _, g in ipairs(Registry.extra) do pcall(function() g:Destroy() end) end
		table.clear(Registry.extra)
		gui:Destroy()
	end

	local cam = workspace.CurrentCamera
	if cam then
		connect(cam:GetPropertyChangedSignal("ViewportSize"), function()
			if visible then scaler.Scale = baseScale() end
		end)
	end

	local top = make("Frame", { Size = udim2New(1, 0, 0, TOP_H), BackgroundTransparency = 1, ZIndex = 2, Parent = body })
	local holidayTrim = buildHolidayTrim(holder, top, W, TOP_H)

	local _, logoText = logoTile(top, 24, 6, letter, cfg.Image, udim2FromOffset(12, floor((TOP_H - 24) / 2) + 2), 13)
	local titleW = IsMobile and 130 or 200
	local titleL = label(top, title, { Font = BOLD, Size = 13, Box = udim2FromOffset(titleW, 16), Pos = udim2FromOffset(43, 9), Z = 2 })
	titleL.TextTruncate = Enum.TextTruncate.AtEnd
	local subL = label(top, cfg.Subtitle or (IsMobile and "Winter Edition · Mobile" or "Winter Edition · v" .. Lib.Version), { Size = 10, Role = "SubText", Box = udim2FromOffset(titleW, 13), Pos = udim2FromOffset(43, 24), Z = 2 })
	subL.TextTruncate = Enum.TextTruncate.AtEnd

	local topLine = make("Frame", { Size = udim2New(1, 0, 0, 1), Position = udim2FromOffset(0, TOP_H), BorderSizePixel = 0, BackgroundTransparency = 0.45, ZIndex = 2, Parent = body })
	bind(topLine, "BackgroundColor3", "Stroke")
	local topBeam = make("Frame", { Size = udim2New(0.24, 0, 0, 1.5), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.2, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = topLine })
	local topBeamGrad = accentGradient(topBeam, 0)
	topBeamGrad.Transparency = NumberSequence.new({ kp(0, 1), kp(0.5, 0.2), kp(1, 1) })

	local searchW = IsMobile and 125 or 178
	local search = make("Frame", { Size = udim2FromOffset(searchW, 24), Position = udim2New(1, -(searchW + 100), 0, floor((TOP_H - 24) / 2) + 2), BorderSizePixel = 0, ZIndex = 2, Parent = top })
	bind(search, "BackgroundColor3", "Surface")
	round(search, 5)
	local searchStroke = outline(search, "Stroke")
	searchStroke.Transparency = 0.48
	local glass = make("Frame", { Size = udim2FromOffset(7, 7), Position = udim2FromOffset(9, 7), BackgroundTransparency = 1, ZIndex = 2, Parent = search })
	pill(glass)
	outline(glass, "SubText", 1.3)
	local handle = make("Frame", { Size = udim2FromOffset(2, 4), Position = udim2FromOffset(16, 13), Rotation = -45, BorderSizePixel = 0, ZIndex = 2, Parent = search })
	bind(handle, "BackgroundColor3", "SubText")
	local sBox = make("TextBox", {
		Size = udim2New(1, -28, 1, 0), Position = udim2FromOffset(24, 0), BackgroundTransparency = 1, Text = "", PlaceholderText = "Search...",
		ClearTextOnFocus = false, Font = FONT, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ClipsDescendants = true, ZIndex = 2, Parent = search,
	})
	bind(sBox, "TextColor3", "Text")
	bind(sBox, "PlaceholderColor3", "SubText")
	sBox.Focused:Connect(function()
		tween(searchStroke, { Color = C("Accent"), Transparency = 0.15 }, FAST)
		tween(search, { Size = udim2FromOffset(searchW + 12, 24), Position = udim2New(1, -(searchW + 112), 0, floor((TOP_H - 24) / 2) + 2) }, SETTLE)
	end)
	sBox.FocusLost:Connect(function()
		tween(searchStroke, { Color = C("Stroke"), Transparency = 0.48 }, FAST)
		tween(search, { Size = udim2FromOffset(searchW, 24), Position = udim2New(1, -(searchW + 100), 0, floor((TOP_H - 24) / 2) + 2) }, FAST)
	end)

	local function winBtn(x, draw, cb, danger)
		local b = make("TextButton", { Size = udim2FromOffset(24, 24), Position = udim2New(1, x, 0, floor((TOP_H - 24) / 2) + 2), Text = "", AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 2, Parent = top })
		bind(b, "BackgroundColor3", "Surface")
		round(b, 5)
		local bsc = make("UIScale", { Scale = 1, Parent = b })
		local st = outline(b, "Stroke")
		st.Transparency = 0.48
		local icons = draw(b)
		b.MouseEnter:Connect(function()
			tween(b, { BackgroundColor3 = danger and c(196, 62, 70) or C("Hover") }, FAST)
			tween(bsc, { Scale = 1.05 }, FAST)
			if danger then for _, ic in ipairs(icons) do tween(ic, { BackgroundColor3 = WHITE }, FAST) end end
		end)
		b.MouseLeave:Connect(function()
			tween(b, { BackgroundColor3 = C("Surface") }, FAST)
			tween(bsc, { Scale = 1 }, FAST)
			for _, ic in ipairs(icons) do tween(ic, { BackgroundColor3 = C("SubText") }, FAST) end
		end)
		b.MouseButton1Down:Connect(function() tween(bsc, { Scale = 0.92 }, MICRO) end)
		b.MouseButton1Up:Connect(function() tween(bsc, { Scale = 1.05 }, PRESS) end)
		b.MouseButton1Click:Connect(cb)
		return b
	end
	local function bar(parent, w, rot)
		local f = make("Frame", { Size = udim2FromOffset(w, 1.5), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), Rotation = rot or 0, BorderSizePixel = 0, ZIndex = 2, Parent = parent })
		pill(f)
		bind(f, "BackgroundColor3", "SubText")
		return f
	end

	function Window:Dialog(o)
		o = o or {}
		local overlay = make("TextButton", { Name = "Dialog", Text = "", AutoButtonColor = false, Size = udim2FromScale(1, 1), BackgroundColor3 = c(0, 0, 0), BackgroundTransparency = 1, BorderSizePixel = 0, ZIndex = 50, Parent = body })
		round(overlay, 8)
		local box = make("CanvasGroup", { Size = udim2FromOffset(min(300, W - 40), 0), AutomaticSize = Enum.AutomaticSize.Y, AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, GroupTransparency = 1, ZIndex = 51, Parent = overlay })
		bind(box, "BackgroundColor3", "Surface")
		round(box, 6)
		outline(box, "Stroke")
		local bs = make("UIScale", { Scale = 0.94, Parent = box })
		local inner = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = box })
		make("UIPadding", { PaddingTop = UDim.new(0, 14), PaddingBottom = UDim.new(0, 14), PaddingLeft = UDim.new(0, 16), PaddingRight = UDim.new(0, 16), Parent = inner })
		make("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder, Parent = inner })
		local tl = label(inner, o.Title or "Confirm", { Font = BOLD, Size = 14, Box = udim2New(1, 0, 0, 18) })
		tl.LayoutOrder = 1
		local cl = label(inner, o.Content or "", { Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y })
		cl.LayoutOrder = 2
		local row = make("Frame", { Size = udim2New(1, 0, 0, 32), BackgroundTransparency = 1, LayoutOrder = 3, Parent = inner })
		make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, HorizontalAlignment = Enum.HorizontalAlignment.Right, VerticalAlignment = Enum.VerticalAlignment.Bottom, Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, Parent = row })

		local closed = false
		local function close()
			if closed then return end
			closed = true
			tween(overlay, { BackgroundTransparency = 1 }, FAST)
			tween(box, { GroupTransparency = 1 }, FAST)
			tween(bs, { Scale = 0.95 }, FAST)
			task.delay(0.16, function() if overlay.Parent then overlay:Destroy() end end)
		end
		for i, b in ipairs(o.Buttons or { { Title = "OK" } }) do
			local btn = make("TextButton", { Size = udim2FromOffset(80, 26), Text = "", AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = i, Parent = row })
			round(btn, 5)
			local bl = label(btn, b.Title or "OK", { Font = BOLD, Size = 11, AlignX = Enum.TextXAlignment.Center, Role = b.Primary and false or "Text", Z = 2 })
			if b.Primary then
				bind(btn, "BackgroundColor3", "Accent")
				reg(function(t) tween(bl, { TextColor3 = onAccent() }, t) end, bl)
			else
				bind(btn, "BackgroundColor3", "Element")
				outline(btn, "Stroke")
			end
			btn.MouseButton1Click:Connect(function()
				close()
				if b.Callback then task.spawn(b.Callback) end
			end)
		end
		tween(overlay, { BackgroundTransparency = 0.48 }, SLOW)
		tween(box, { GroupTransparency = 0 }, SLOW)
		tween(bs, { Scale = 1 }, PANEL)
		return { Close = close }
	end

	local function askClose()
		if cfg.ConfirmClose == false then return destroy() end
		Window:Dialog({
			Title = "Close " .. title .. "?",
			Content = "This unloads the interface and disables active features.",
			Buttons = { { Title = "Cancel" }, { Title = "Close", Primary = true, Callback = destroy } },
		})
	end

	winBtn(-34, function(b) return { bar(b, 10, 45), bar(b, 10, -45) } end, askClose, true)
	winBtn(-62, function(b) return { bar(b, 10, 0) } end, function() setVisible(false) end)
	winBtn(-90, function(b)
		local dot = make("Frame", { Size = udim2FromOffset(9, 9), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, ZIndex = 2, Parent = b })
		pill(dot)
		bind(dot, "BackgroundColor3", "Accent")
		return {}
	end, function()
		local idx = table.find(ThemeNames, State.Theme) or 0
		Window:SetTheme(ThemeNames[idx % #ThemeNames + 1])
	end)
	makeDraggable(top, holder)

	local side = make("Frame", { Size = udim2New(0, sideW, 1, -(TOP_H + 1)), Position = udim2FromOffset(0, TOP_H + 1), BorderSizePixel = 0, ZIndex = 1, Parent = body })
	bind(side, "BackgroundColor3", "Surface")
	side.BackgroundTransparency = 0.18

	local sideBorder = make("Frame", { Size = udim2New(0, 1, 1, -(TOP_H + 1)), Position = udim2FromOffset(sideW, TOP_H + 1), BorderSizePixel = 0, BackgroundTransparency = 0.45, ZIndex = 2, Parent = body })
	bind(sideBorder, "BackgroundColor3", "Stroke")

	local pcardH = IsMobile and 38 or 42
	local tabsFrame = make("ScrollingFrame", {
		Size = udim2New(1, -12, 1, -(pcardH + 18)), Position = udim2FromOffset(6, 7), BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 2, CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y, ElasticBehavior = Enum.ElasticBehavior.Never, Parent = side,
	})
	bind(tabsFrame, "ScrollBarImageColor3", "Stroke")
	make("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder, Parent = tabsFrame })

	local pcard = make("Frame", { Size = udim2New(1, -12, 0, pcardH), Position = udim2New(0, 6, 1, -(pcardH + 6)), BorderSizePixel = 0, Parent = side })
	bind(pcard, "BackgroundColor3", "Element")
	round(pcard, 5)
	local pst = outline(pcard, "Stroke")
	pst.Transparency = 0.56
	local avSz = IsMobile and 24 or 26
	local avatar = make("ImageLabel", { Size = udim2FromOffset(avSz, avSz), Position = udim2FromOffset(7, floor((pcardH - avSz) / 2)), BorderSizePixel = 0, Parent = pcard })
	bind(avatar, "BackgroundColor3", "Stroke")
	pill(avatar)
	outline(avatar, "Stroke", 1)
	local online = make("Frame", { Size = udim2FromOffset(7, 7), Position = udim2FromOffset(7 + avSz - 6, floor((pcardH + avSz) / 2) - 6), BackgroundColor3 = c(74, 196, 128), BorderSizePixel = 0, ZIndex = 2, Parent = pcard })
	pill(online)
	outline(online, "Element", 1.4)
	local dn = label(pcard, LocalPlayer.DisplayName, { Font = BOLD, Size = 11, Box = udim2New(1, -(avSz + 16), 0, 14), Pos = udim2FromOffset(avSz + 13, 6) })
	dn.TextTruncate = Enum.TextTruncate.AtEnd
	local un = label(pcard, "@" .. LocalPlayer.Name, { Size = 9, Role = "SubText", Box = udim2New(1, -(avSz + 16), 0, 12), Pos = udim2FromOffset(avSz + 13, 20) })
	un.TextTruncate = Enum.TextTruncate.AtEnd
	task.spawn(function()
		local ok, img = pcall(Players.GetUserThumbnailAsync, Players, LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
		if ok and alive and avatar.Parent then avatar.Image = img end
	end)

	local pages = make("Frame", { Size = udim2New(1, -(sideW + 18), 1, -(TOP_H + 14)), Position = udim2FromOffset(sideW + 10, TOP_H + 8), BackgroundTransparency = 1, ClipsDescendants = true, ZIndex = 2, Parent = body })

	local query = ""
	local currentTab
	local function applyFilter(tab)
		if not tab then return end
		for _, it in ipairs(tab.items) do
			if it.f.Parent then
				it.f.Visible = query == "" or it.name:find(query, 1, true) ~= nil or it.sec.title:find(query, 1, true) ~= nil
			end
		end
		for _, s in ipairs(tab.sections) do
			if query == "" then
				s.Frame.Visible = true
			else
				local any = s.title:find(query, 1, true) ~= nil
				if not any then
					for _, it in ipairs(tab.items) do
						if it.sec == s and it.f.Visible then any = true break end
					end
				end
				s.Frame.Visible = any
			end
		end
	end
	sBox:GetPropertyChangedSignal("Text"):Connect(function()
		query = string.lower(sBox.Text)
		applyFilter(currentTab)
	end)

	local tabs = {}
	function Window:AddTab(name, icon)
		local tab = { selected = false, hov = false, items = {}, sections = {}, name = name }
		local tabH = IsMobile and 30 or 28
		local btn = make("TextButton", { Size = udim2New(1, 0, 0, tabH), Text = "", AutoButtonColor = false, BorderSizePixel = 0, BackgroundTransparency = 1, LayoutOrder = #tabs + 1, ClipsDescendants = true, Parent = tabsFrame })
		bind(btn, "BackgroundColor3", "Element")
		round(btn, 5)
		local ind = make("Frame", { Size = udim2FromOffset(2.5, 0), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 4, 0.5, 0), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = btn })
		pill(ind)
		accentGradient(ind, 90)

		local x = 12
		local iconObj, iconIsImg
		if icon ~= nil and icon ~= "" then
			local si = tostring(icon)
			iconIsImg = typeof(icon) == "number" or si:match("^rbxasset") ~= nil or si:match("^%d+$") ~= nil
			if iconIsImg then
				iconObj = make("ImageLabel", { Size = udim2FromOffset(14, 14), Position = udim2New(0, 10, 0.5, -7), BackgroundTransparency = 1, Image = si:match("^%d+$") and ("rbxassetid://" .. si) or si, ZIndex = 2, Parent = btn })
			else
				iconObj = make("TextLabel", { Size = udim2FromOffset(15, 15), Position = udim2New(0, 9, 0.5, -7.5), BackgroundTransparency = 1, Text = si, Font = BOLD, TextSize = 11, ZIndex = 2, Parent = btn })
			end
			x = 28
		end
		local lbl = make("TextLabel", { Size = udim2New(1, -(x + 6), 1, 0), Position = udim2FromOffset(x, 0), BackgroundTransparency = 1, Text = name, Font = FONT, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 2, Parent = btn })

		local function paint(t)
			local s = tab.selected
			local txt = s and C("Text") or (tab.hov and C("Text") or C("SubText"))
			lbl.Font = s and BOLD or FONT
			tween(btn, { BackgroundTransparency = s and 0.14 or (tab.hov and 0.56 or 1) }, t)
			tween(lbl, { TextColor3 = txt, Position = udim2FromOffset(x + ((s or tab.hov) and 2 or 0), 0) }, t)
			tween(ind, { Size = udim2FromOffset(2.5, s and 14 or (tab.hov and 6 or 0)) }, t == false and false or SETTLE)
			if iconObj then
				if iconIsImg then tween(iconObj, { ImageColor3 = s and C("Accent") or C("SubText") }, t)
				else tween(iconObj, { TextColor3 = s and C("Accent") or txt }, t) end
			end
		end
		reg(paint, btn)
		tab.paint = paint

		local page = make("ScrollingFrame", {
			Size = udim2FromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
			CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y,
			Visible = false, Parent = pages,
		})
		bind(page, "ScrollBarImageColor3", "Stroke")
		make("UIPadding", { PaddingRight = UDim.new(0, 5), PaddingLeft = UDim.new(0, 1), PaddingTop = UDim.new(0, 1), PaddingBottom = UDim.new(0, 8), Parent = page })

		local left, right
		if IsMobile then
			local stack = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = page })
			make("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, Parent = stack })
			left, right = stack, stack
		else
			local cols = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = page })
			make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 10), VerticalAlignment = Enum.VerticalAlignment.Top, SortOrder = Enum.SortOrder.LayoutOrder, Parent = cols })
			local function column(order)
				local col = make("Frame", { Size = udim2New(0.5, -5, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = order, Parent = cols })
				make("UIListLayout", { Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, Parent = col })
				return col
			end
			left, right = column(1), column(2)
		end

		tab.page = page
		table.insert(tabs, tab)

		local function choose()
			for _, t in ipairs(tabs) do
				if t ~= tab then t.selected = false; t.page.Visible = false; t.paint(FAST) end
			end
			tab.selected = true
			currentTab = tab
			page.Position = udim2FromOffset(0, 8)
			page.Visible = true
			tween(page, { Position = udim2FromOffset(0, 0) }, PANEL)
			-- Staggered section settle entrance
			for idx, sec in ipairs(tab.sections) do
				local sc = sec.Scale
				if sc and sc.Parent then
					sc.Scale = 0.98
					task.delay(min(idx - 1, 5) * 0.025, function()
						if sc.Parent and tab.selected then tween(sc, { Scale = 1 }, SETTLE) end
					end)
				end
			end
			paint(FAST)
			applyFilter(tab)
		end
		tab.choose = choose
		btn.MouseButton1Click:Connect(function() ripple(btn); choose() end)
		btn.MouseEnter:Connect(function() tab.hov = true; paint(FAST) end)
		btn.MouseLeave:Connect(function() tab.hov = false; paint(FAST) end)
		if #tabs == 1 then choose() end

		function tab:AddSection(stitle, sideName)
			local parent = (sideName == "Right") and right or left
			local frame = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BorderSizePixel = 0, LayoutOrder = nextOrder(parent), Parent = parent })
			bind(frame, "BackgroundColor3", "Surface")
			registerGlass(frame, 0.92)
			round(frame, 6)
			local secScale = make("UIScale", { Scale = 1, Parent = frame })
			local fs = outline(frame, "Stroke")
			fs.Transparency = 0.48
			make("UIPadding", { PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 8), PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8), Parent = frame })
			make("UIListLayout", { Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder, Parent = frame })
			local secObj = setmetatable({ Frame = frame, Scale = secScale, Tab = tab, title = string.lower(stitle or "") }, Section)
			if stitle then
				local hd = make("Frame", { Size = udim2New(1, 0, 0, 16), BackgroundTransparency = 1, LayoutOrder = nextOrder(frame), Parent = frame })
				local accentDot = make("Frame", { Size = udim2FromOffset(4, 4), Position = udim2New(0, 1, 0.5, -2), Rotation = 45, BorderSizePixel = 0, Parent = hd })
				round(accentDot, 1)
				bind(accentDot, "BackgroundColor3", "Accent")
				label(hd, string.upper(stitle), { Font = BOLD, Size = 9, Role = "SubText", Box = udim2New(1, -12, 1, 0), Pos = udim2FromOffset(10, 0) })
				local ln = make("Frame", { Size = udim2New(1, 0, 0, 1), BorderSizePixel = 0, BackgroundTransparency = 0.58, LayoutOrder = nextOrder(frame), Parent = frame })
				bind(ln, "BackgroundColor3", "Stroke")
			end
			table.insert(tab.sections, secObj)
			return secObj
		end
		return tab
	end

	function Window:SelectTab(name)
		for _, t in ipairs(tabs) do
			if t.name == name then t.choose() return true end
		end
		return false
	end

	local lSize = IsMobile and 48 or 42
	launcher = make("TextButton", {
		Name = "Launcher", Size = udim2FromOffset(lSize, lSize), Position = udim2New(0, 18, 0, 72), Text = letter, Font = BOLD,
		TextSize = floor(lSize * 0.44), AutoButtonColor = false, BorderSizePixel = 0, Visible = false, ZIndex = 5, Parent = gui,
	})
	bind(launcher, "BackgroundColor3", "Surface")
	bind(launcher, "TextColor3", "Text")
	round(launcher, 8)
	spinStroke(launcher, 1.25)
	-- Tiny snow-cap trim on launcher
	local lSnow = make("Frame", {
		Size = udim2New(0.68, 0, 0, 2), AnchorPoint = Vector2.new(0.5, 0), Position = udim2New(0.5, 0, 0, -1),
		BackgroundColor3 = c(236, 246, 255), BackgroundTransparency = 0.25, BorderSizePixel = 0, ZIndex = 6, Parent = launcher,
	})
	pill(lSnow)
	logoImage(launcher, cfg.Image, launcher, 8)
	launchScale = make("UIScale", { Parent = launcher })
	local lDrag = makeDraggable(launcher, launcher)
	launcher.MouseEnter:Connect(function() tween(launcher, { BackgroundColor3 = C("Hover") }, FAST); tween(launchScale, { Scale = 1.07 }, SETTLE) end)
	launcher.MouseLeave:Connect(function() tween(launcher, { BackgroundColor3 = C("Surface") }, FAST); tween(launchScale, { Scale = 1 }, FAST) end)
	launcher.Activated:Connect(function() if not lDrag.moved() and not visible then setVisible(true) end end)

	function Window:AddMobileButton() return { Set = function() end, Get = function() return false end } end
	function Window:SetMobileButtons() end
	function Window:SetMobileSize() end

	local toastW = IsMobile and 235 or 270
	local toasts = make("Frame", { Size = udim2New(0, toastW, 1, -28), AnchorPoint = Vector2.new(1, 0), Position = udim2New(1, -14, 0, 14), BackgroundTransparency = 1, ZIndex = 10, Parent = gui })
	make("UIListLayout", { Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder, VerticalAlignment = Enum.VerticalAlignment.Bottom, HorizontalAlignment = Enum.HorizontalAlignment.Right, Parent = toasts })

	function Window:Notify(ntitle, msg, dur, kind)
		if not alive or not toasts.Parent then return end
		if type(ntitle) == "table" then
			local tbl = ntitle
			ntitle, msg, dur, kind = tbl.Title, tbl.Content or tbl.Text, tbl.Duration, tbl.Type
		end
		ntitle = tostring(ntitle or "Notification")
		dur = tonumber(dur) or 3
		kind = (kind and KindGlyph[kind]) and kind or "Info"
		local function col() return KindColor[kind] or C("Accent") end

		local slot = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, ClipsDescendants = false, LayoutOrder = nextOrder(toasts), Parent = toasts })
		local t = make("CanvasGroup", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Position = udim2FromOffset(toastW + 20, 0), BorderSizePixel = 0, GroupTransparency = 1, Parent = slot })
		bind(t, "BackgroundColor3", "Surface")
		round(t, 6)
		local tst = outline(t, "Stroke")
		tst.Transparency = 0.35
		make("Frame", { Size = udim2New(0, 2.5, 1, 0), BorderSizePixel = 0, BackgroundColor3 = col(), Parent = t })
		local inner = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = t })
		make("UIPadding", { PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 10), PaddingLeft = UDim.new(0, 12), PaddingRight = UDim.new(0, 10), Parent = inner })
		make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = inner })
		local tl = label(inner, ntitle, { Font = BOLD, Size = 12, Box = udim2New(1, 0, 0, 15) })
		tl.LayoutOrder = 1
		local ml = label(inner, msg or "", { Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y })
		ml.LayoutOrder = 2
		local prog = make("Frame", { Size = udim2New(1, 0, 0, 1.5), Position = udim2New(0, 0, 1, -1.5), BorderSizePixel = 0, BackgroundColor3 = col(), BackgroundTransparency = 0.25, Parent = t })
		local hitN = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 5, Parent = t })

		local gone, hovered = false, false
		local function dismiss()
			if gone or not slot.Parent then return end
			gone = true
			tween(t, { Position = udim2FromOffset(toastW + 20, 0), GroupTransparency = 1 }, TweenInfo.new(0.2, Enum.EasingStyle.Quint, Enum.EasingDirection.In))
			task.delay(0.2, function()
				if not slot.Parent then return end
				local hgt = slot.AbsoluteSize.Y
				slot.AutomaticSize = Enum.AutomaticSize.None
				slot.ClipsDescendants = true
				slot.Size = udim2New(1, 0, 0, hgt)
				tween(slot, { Size = udim2New(1, 0, 0, 0) }, TweenInfo.new(0.16, Enum.EasingStyle.Quad, Enum.EasingDirection.Out))
				task.delay(0.18, function() if slot.Parent then slot:Destroy() end end)
			end)
		end
		hitN.MouseEnter:Connect(function() hovered = true; tween(tst, { Transparency = 0.1 }, FAST) end)
		hitN.MouseLeave:Connect(function() hovered = false; tween(tst, { Transparency = 0.35 }, FAST) end)
		hitN.MouseButton1Click:Connect(dismiss)
		tween(t, { Position = udim2FromOffset(0, 0), GroupTransparency = 0 }, PANEL)
		tween(prog, { Size = udim2New(0, 0, 0, 1.5) }, TweenInfo.new(dur, Enum.EasingStyle.Linear))
		task.delay(dur, function()
			if hovered and not gone and slot.Parent then
				task.delay(1.2, dismiss)
			else
				dismiss()
			end
		end)
		return { Dismiss = dismiss }
	end

	-- Consolidated single Heartbeat loop for Window + Optional FPS + Holiday Trim
	local statLabel = make("TextLabel", { Size = udim2FromOffset(170, 22), Position = udim2New(1, -180, 0, 8), BackgroundTransparency = 1, Text = "", Font = BOLD, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Right, Visible = false, ZIndex = 6, Parent = gui })
	bind(statLabel, "TextColor3", "SubText")
	local statAcc, statFrames = 0, 0
	local clock, rbAcc, moveAcc, cachedMoving = 0, 0, 0, false

	connect(RunService.Heartbeat, function(dt)
		clock += dt

		if UI.look.border then
			local rot = clock * 42
			for i = #spinners, 1, -1 do
				local e = spinners[i]
				if e.g.Parent then e.g.Rotation = (rot + e.ofs) % 360 else table.remove(spinners, i) end
			end
		end

		if visible then
			if wash.Visible then washGrad.Rotation = 35 + sin(clock * 0.25) * 14 end
			if UI.look.shimmer then
				topBeam.Visible = true
				topBeam.Position = udim2FromScale(0.5 + sin(clock * 0.65) * 0.36, 0.5)
			else
				topBeam.Visible = false
			end
			holidayTrim.update(clock, UI.look.lights, UI.look.snowCap)
			vBackdrop.step(dt, clock)
		end

		-- Throttled movement transparency check (10Hz instead of 60-240Hz)
		if visible and not transitioning then
			moveAcc += dt
			if moveAcc >= 0.1 then
				moveAcc = 0
				cachedMoving = UI.look.moveFade and isCharacterMoving() or false
			end
			local targetFade = cachedMoving and clamp(UI.look.moveFadeAmount, 0, 0.85) or 0
			if abs(targetFade - curMoveFade) > 0.002 then
				local speed = clamp(UI.look.moveFadeSpeed or 8, 2, 20)
				curMoveFade += (targetFade - curMoveFade) * min(1, dt * speed)
				body.GroupTransparency = curMoveFade
				shadow.ImageTransparency = clamp(0.44 + curMoveFade * 0.42, 0, 1)
				if UI.look.glow then glowImg.ImageTransparency = clamp(0.89 + curMoveFade * 0.1, 0, 1) end
				borderStroke.Transparency = clamp((UI.look.border and 0.16 or 0.38) + curMoveFade * 0.5, 0, 1)
			elseif curMoveFade ~= targetFade then
				curMoveFade = targetFade
				body.GroupTransparency = curMoveFade
			end
		end

		if UI.look.rainbow then
			rbAcc += dt
			if rbAcc >= 0.06 then
				rbAcc = 0
				State.Accent = Color3.fromHSV((clock * 0.08 * UI.look.rainbowSpeed) % 1, 0.62, 0.96)
				refreshAll(false)
			end
		end

		if statLabel.Visible then
			statAcc += dt
			statFrames += 1
			if statAcc >= 0.5 then
				local ok, p = pcall(function() return StatsService.Network.ServerStatsItem["Data Ping"]:GetValue() end)
				local pingText = ok and ("  |  " .. floor(p) .. " ms") or ""
				statLabel.Text = floor(statFrames / statAcc + 0.5) .. " FPS" .. pingText
				statAcc, statFrames = 0, 0
			end
		end
	end)

	connect(UserInputService.InputBegan, function(i, processed)
		if processed or State.Listening then return end
		if i.KeyCode == key then setVisible(not visible) end
	end)

	function Window:SetVisible(v) setVisible(v) end
	function Window:Toggle() setVisible(not visible) end
	function Window:IsVisible() return visible end
	function Window:Destroy() destroy() end
	function Window:SetKey(k) key = k end
	function Window:OnThemeChanged(fn) table.insert(themeHooks, fn) end
	function Window:RefreshTheme(instant)
		refreshAll(instant and false or SLOW)
		vBackdrop.paint()
	end
	function Window:SetTheme(name)
		if Themes[name] then
			State.Theme = name
			UI.look.theme = name
			refreshAll(SLOW)
			vBackdrop.paint()
			for _, fn in ipairs(themeHooks) do pcall(fn, name) end
			saveSoon()
		end
	end
	function Window:SetAccent(col)
		State.BaseAccent = col
		if not UI.look.rainbow then State.Accent = col end
		UI.look.customAccent = col ~= nil
		if col then UI.look.accent = col:ToHex() end
		refreshAll(false)
		vBackdrop.paint()
		saveSoon()
	end
	function Window:SetRainbow(on)
		UI.look.rainbow = on and true or false
		if not on then State.Accent = State.BaseAccent; refreshAll(SLOW); vBackdrop.paint() end
		saveSoon()
	end
	function Window:SetOpacity(x)
		State.Opacity = x
		UI.look.opacity = x
		for i = #glassList, 1, -1 do
			local e = glassList[i]
			if e.f.Parent then e.f.BackgroundTransparency = clamp(1 - x * e.mult, 0, 0.94)
			else table.remove(glassList, i) end
		end
		saveSoon()
	end
	function Window:SetRounding(x)
		State.Rounding = x
		UI.look.rounding = x
		for i = #corners, 1, -1 do
			local e = corners[i]
			if e.c.Parent then e.c.CornerRadius = UDim.new(0, floor(e.r * x + 0.5))
			else table.remove(corners, i) end
		end
		saveSoon()
	end
	function Window:SetScale(x)
		State.Scale = x
		UI.look.scale = x
		if visible then scaler.Scale = baseScale() end
		saveSoon()
	end
	function Window:SetBorder(on) UI.look.border = on and true or false; refreshAll(false); saveSoon() end
	function Window:SetGlow(on)
		UI.look.glow = on and true or false
		wash.Visible = UI.look.glow
		tween(glowImg, { ImageTransparency = (visible and UI.look.glow) and clamp(0.89 + curMoveFade * 0.1, 0, 1) or 1 }, SLOW)
		saveSoon()
	end
	function Window:SetBlur(on)
		UI.look.blur = on and true or false
		tween(blur, { Size = (visible and UI.look.blur) and 10 or 0 }, SLOW)
		saveSoon()
	end
	function Window:SetRipple(on) UI.look.ripple = on and true or false; saveSoon() end
	function Window:SetShimmer(on) UI.look.shimmer = on and true or false; saveSoon() end
	function Window:SetHolidayTrim(lights, snowCap)
		if lights ~= nil then UI.look.lights = lights and true or false end
		if snowCap ~= nil then UI.look.snowCap = snowCap and true or false end
		saveSoon()
	end
	function Window:SetMoveFade(on)
		UI.look.moveFade = on and true or false
		if not on and visible and not transitioning then
			curMoveFade = 0
			tween(body, { GroupTransparency = 0 }, FAST)
			extras(true, FAST)
		end
		saveSoon()
	end
	function Window:SetMoveFadeAmount(x)
		UI.look.moveFadeAmount = clamp(x, 0, 0.85)
		saveSoon()
	end
	function Window:SetVBackdrop(on, style, opacity, anim)
		if on ~= nil then UI.look.vBg = on and true or false end
		if style ~= nil then UI.look.vBgStyle = style end
		if opacity ~= nil then UI.look.vBgOpacity = clamp(opacity, 0, 1) end
		if anim ~= nil then UI.look.vBgAnim = anim and true or false end
		vBackdrop.rebuild()
		saveSoon()
	end
	function Window:SetLauncher(text, size)
		if text and text ~= "" then launcher.Text = text; logoText.Text = text end
		if size then launcher.Size = udim2FromOffset(size, size); launcher.TextSize = floor(size * 0.44) end
	end
	function Window:SetFPSCounter(on) statLabel.Visible = on end

	local function openAnim()
		if not alive or not visible then return end
		transitioning = true
		scaler.Scale = baseScale() * 0.96
		tween(scaler, { Scale = baseScale() }, PANEL)
		tween(body, { GroupTransparency = 0 }, SLOW)
		extras(true, SLOW)
		task.delay(0.26, function()
			if alive and visible then transitioning = false end
		end)
	end

	-- Fast, refined intro (0.42s instead of 0.72s)
	local function intro(done)
		if cfg.Intro == false then transitioning = false; return done() end
		local sp = make("CanvasGroup", { Size = udim2FromOffset(216, 98), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, GroupTransparency = 1, ZIndex = 20, Parent = gui })
		bind(sp, "BackgroundColor3", "Background")
		round(sp, 8)
		outline(sp, "Stroke")
		local ss = make("UIScale", { Scale = 0.94, Parent = sp })
		logoTile(sp, 32, 7, letter, cfg.Image, udim2New(0.5, -16, 0, 14), 16)
		label(sp, title, { Font = BOLD, Size = 13, AlignX = Enum.TextXAlignment.Center, Box = udim2New(1, 0, 0, 16), Pos = udim2FromOffset(0, 50) })
		local trk = make("Frame", { Size = udim2New(1, -56, 0, 2.5), Position = udim2FromOffset(28, 76), BorderSizePixel = 0, Parent = sp })
		pill(trk)
		bind(trk, "BackgroundColor3", "Stroke")
		local fl = make("Frame", { Size = udim2FromScale(0, 1), BackgroundColor3 = WHITE, BorderSizePixel = 0, Parent = trk })
		pill(fl)
		accentGradient(fl, 0)
		tween(sp, { GroupTransparency = 0 }, FAST)
		tween(ss, { Scale = 1 }, PANEL)
		tween(fl, { Size = udim2FromScale(1, 1) }, TweenInfo.new(0.36, Enum.EasingStyle.Quart, Enum.EasingDirection.Out))
		task.delay(0.42, function()
			if not sp.Parent then return end
			tween(sp, { GroupTransparency = 1 }, FAST)
			tween(ss, { Scale = 1.03 }, FAST)
			task.delay(0.14, function() if sp.Parent then sp:Destroy() end end)
			done()
		end)
	end

	task.defer(function()
		if not alive then return end
		intro(openAnim)
	end)

	return Window
end

--------------------------------------------------------------------------------
-- FX Engine (Clean vector decorations, lazy-build, pooled transients)
--------------------------------------------------------------------------------
local fx = UI.fx
local FX = { parts = {}, bokehParts = {}, decoItems = {}, decoTicks = {}, alpha = 0 }
local Hud = {}
Lib.FX, Lib.Hud = FX, Hud

local function mix(a, b, t) return a + (b - a) * t end

local FXStyles = {
	["Nordic Snowfall"] = {
		colors = { c(242,248,255), c(208,232,248), c(248,218,148), c(232,126,132) },
		glyphs = { "❄", "❅", "✦", "•" },
		textColors = { c(246,250,255), c(204,230,248), c(246,214,136) },
		size = { 8, 16 }, vx = { -0.012, 0.012 }, vy = { 0.028, 0.072 },
		sway = 0.018, spin = 24, glow = true, twinkle = true, shooting = true, count = 68, vig = c(10, 20, 18), deco = "christmas_clean",
	},
	["Christmas Eve"] = {
		colors = { c(255,255,255), c(215,240,255), c(250,224,158), c(238,142,148) },
		glyphs = { "❄", "❅", "❆", "✦", "•" },
		textColors = { c(255,255,255), c(215,242,255), c(250,226,162), c(238,118,128), c(128,228,168) },
		size = { 9, 18 }, vx = { -0.014, 0.014 }, vy = { 0.032, 0.078 },
		sway = 0.02, spin = 28, twinkle = true, shooting = true, count = 72, vig = c(12, 24, 19), deco = "christmas_clean",
	},
	["Holiday Blizzard"] = { colors = { c(255,255,255), c(205,235,255), c(240,248,255) }, size = {2,6}, vx = {0.055,0.125}, vy = {0.075,0.16}, sway = 0.024, glow = true, count = 95, vig = c(14,28,44), deco = "christmas_clean" },
	["North Pole Aurora"] = { colors = { c(110,238,186), c(120,204,248), c(248,226,158) }, size = {2,5}, vx = {-0.01,0.01}, vy = {0.016,0.045}, sway = 0.018, glow = true, twinkle = true, shooting = true, count = 66, vig = c(8,28,24), deco = "aurora" },
	["Cozy Hearth Embers"] = { colors = { c(248,148,58), c(242,98,42), c(250,214,116) }, size = {2,6}, vx = {-0.012,0.012}, vy = {-0.088,-0.028}, sway = 0.024, glow = true, twinkle = true, count = 58, vig = c(42,16,8) },
	["Silent Night Starlight"] = { colors = { c(252,244,212), c(195,224,252), c(248,214,132) }, glyphs = { "✦", "✧", "⋆", "❄" }, textColors = { c(250,228,158), c(220,236,252), c(255,255,255) }, size = {8,15}, vx = {-0.005,0.005}, vy = {0.014,0.036}, sway = 0.012, spin = 16, glow = true, twinkle = true, shooting = true, count = 62, vig = c(8,14,30), deco = "christmas_clean" },
	["Arctic Diamond Dust"] = { colors = { c(255,255,255), c(174,234,252), c(212,244,255) }, glyphs = { "✧", "❅", "⋆" }, textColors = { c(255,255,255), c(178,236,252), c(136,210,248) }, size = {7,14}, vx = {-0.008,0.008}, vy = {0.018,0.048}, sway = 0.014, spin = 24, glow = true, twinkle = true, count = 74, vig = c(10,24,40), deco = "aurora" },
	["Frost Snowfall"] = { colors = { c(255,255,255), c(192,224,252) }, size = {2,5}, vx = {-0.01,0.01}, vy = {0.032,0.082}, sway = 0.014, glow = true, count = 72, vig = c(18,36,64) },
	["Celestial Stardust"] = { colors = { c(255,255,255), c(174,202,252), c(250,224,152) }, size = {2,5}, vx = {-0.004,0.004}, vy = {-0.012,-0.004}, sway = 0.006, glow = true, twinkle = true, count = 64, vig = c(8,12,38), shooting = true },
	["Golden Sparkles"] = { glyphs = { "✦", "✧", "⋆", "•" }, textColors = { c(248,214,108), c(252,242,198), c(242,174,76) }, size = {9,16}, vx = {-0.007,0.007}, vy = {-0.036,-0.012}, sway = 0.016, spin = 22, twinkle = true, count = 48, vig = c(34,24,8) },
	["Sakura Petals"] = { glyphs = { "🌸" }, size = {12,18}, vx = {0.028,0.065}, vy = {0.028,0.055}, sway = 0.026, spin = 42, count = 22, vig = c(56,20,36) },
	["Rising Embers"] = { colors = { c(248,124,46), c(242,78,34), c(250,192,88) }, size = {2,5}, vx = {-0.01,0.01}, vy = {-0.098,-0.038}, sway = 0.022, glow = true, twinkle = true, count = 52, vig = c(52,14,4) },
	["Aurora Sky"] = { colors = { c(255,255,255), c(176,246,222), c(196,182,248) }, size = {1,3}, vx = {-0.002,0.002}, vy = {-0.004,0.004}, sway = 0.004, twinkle = true, glow = true, count = 54, vig = c(4,22,28), deco = "aurora" },
	["Ocean Bubbles"] = { colors = { c(170,228,252), c(120,196,248), c(204,246,255) }, size = {4,11}, vx = {-0.004,0.004}, vy = {-0.065,-0.02}, sway = 0.018, hollow = true, count = 34, vig = c(4,28,52), deco = "ocean" },
	["Fireflies"] = { colors = { c(192,248,120), c(252,236,138) }, size = {3,5}, vx = {-0.01,0.01}, vy = {-0.01,0.01}, sway = 0.03, glow = true, twinkle = true, wander = true, count = 30, vig = c(8,26,16) },
	["Matrix Code"] = { glyphs = { "0", "1", "ア", "カ", "サ", "タ", "Z", "7" }, textColors = { c(0,235,120), c(120,245,170), c(0,180,90) }, font = Enum.Font.Code, norot = true, flicker = true, size = {10,16}, vx = {0,0}, vy = {0.12,0.28}, sway = 0, count = 58, vig = c(0,28,10) },
	["Neon Rain"] = { colors = { c(86,180,248), c(150,124,248), c(0,228,248) }, size = {1,2}, stretch = 15, vx = {0.01,0.02}, vy = {0.52,0.86}, sway = 0, count = 64, vig = c(6,10,40), deco = "storm" },
}
table.clear(StyleNames)
for name in pairs(FXStyles) do table.insert(StyleNames, name) end
table.sort(StyleNames)
table.insert(StyleNames, "None")
Lib.FXStyles = FXStyles

function FX.Set(k, v)
	fx[k] = v
	if k == "style" or k == "density" or k == "tint" or k == "deco" or k == "bokeh" then
		if FX.Rebuild then FX.Rebuild() end
	elseif k == "vignette" and FX.RefreshVignette then
		FX.RefreshVignette()
	end
	saveSoon()
end

function FX.Build(window)
	local gui = make("ScreenGui", { Name = "VersikFX", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 90, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	table.insert(Registry.extra, gui)
	local topGui = make("ScreenGui", { Name = "VersikFXTop", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 110, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	table.insert(Registry.extra, topGui)
	local root = make("Frame", { Name = "Root", Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ClipsDescendants = true, Visible = false, Parent = gui })
	local bokehLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ZIndex = 1, Parent = root })
	local partLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ZIndex = 2, Parent = root })
	local decoLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ZIndex = 3, Parent = root })
	local topLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Parent = topGui })
	local holder = window.Gui:FindFirstChild("Holder")

	local cachedVP = Vector2.new(1280, 720)
	local function updateVP()
		local cam = workspace.CurrentCamera
		if cam then cachedVP = cam.ViewportSize end
		return cachedVP
	end
	updateVP()

	local edges = {}
	for _, d in ipairs({
		{ udim2New(1, 0, 0.34, 0), udim2New(0, 0, 0, 0), Vector2.new(0, 0), 90 },
		{ udim2New(1, 0, 0.34, 0), udim2New(0, 0, 1, 0), Vector2.new(0, 1), 270 },
		{ udim2New(0.24, 0, 1, 0), udim2New(0, 0, 0, 0), Vector2.new(0, 0), 0 },
		{ udim2New(0.24, 0, 1, 0), udim2New(1, 0, 0, 0), Vector2.new(1, 0), 180 },
	}) do
		local f = make("Frame", { Size = d[1], Position = d[2], AnchorPoint = d[3], BorderSizePixel = 0, BackgroundTransparency = 1, ZIndex = 1, Parent = root })
		make("UIGradient", { Rotation = d[4], Transparency = NumberSequence.new(0, 1), Parent = f })
		table.insert(edges, f)
	end

	function FX.RefreshVignette()
		local col
		if fx.tint == "Theme" or not (FX.style and FX.style.vig) then
			local a = C("Accent")
			col = Color3.new(a.R * 0.22, a.G * 0.22, a.B * 0.22)
		else
			col = FX.style.vig
		end
		for i = 1, 4 do edges[i].BackgroundColor3 = col end
	end

	local decoGen = 0
	local Deco = {}
	local function D(inst, prop, base)
		local it = { inst = inst, prop = prop, base = base }
		table.insert(FX.decoItems, it)
		return it
	end
	local function disc(parent, d, pos, col, z)
		local f = make("Frame", { Size = udim2FromOffset(d, d), AnchorPoint = Vector2.new(0.5, 0.5), Position = pos, BackgroundColor3 = col, BorderSizePixel = 0, ZIndex = z or 3, Parent = parent })
		make("UICorner", { CornerRadius = UDim.new(1, 0), Parent = f })
		return f
	end

	-- Tasteful vector-only Christmas backdrop: soft aurora ribbon, minimal crescent moon, gentle corner pine glow
	function Deco.christmas_clean(layer)
		local ticks = FX.decoTicks
		local V = updateVP()
		local u = clamp(V.Y / 720, 0.55, 1.25)

		-- Soft northern-light bands
		local aCols = {
			{ c(38, 178, 126), c(72, 162, 224) },
			{ c(212, 74, 86), c(236, 192, 108) },
		}
		for i = 1, 2 do
			local band = make("Frame", { Size = udim2New(1.5, 0, 0.2, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = layer })
			make("UIGradient", { Color = ColorSequence.new(aCols[i][1], aCols[i][2]), Transparency = NumberSequence.new({ kp(0, 1), kp(0.5, 0.4), kp(1, 1) }), Rotation = 90, Parent = band })
			local it = D(band, "BackgroundTransparency", 0.90)
			table.insert(ticks, function(_, t)
				band.Position = udim2FromScale(0.5 + 0.08 * sin(t * 0.07 * fx.speed + i * 2), 0.1 + i * 0.055)
				band.Rotation = -4 + 3 * sin(t * 0.09 * fx.speed + i)
				it.base = 0.88 + 0.05 * (0.5 + 0.5 * sin(t * 0.3 + i))
			end)
		end

		-- Minimal luminous winter moon (clean vector, zero emojis)
		local mpos = udim2FromScale(0.87, 0.17)
		local halo = D(disc(layer, 210 * u, mpos, c(224, 238, 255), 3), "BackgroundTransparency", 0.95)
		local halo2 = D(disc(layer, 138 * u, mpos, c(236, 246, 255), 3), "BackgroundTransparency", 0.92)
		local moon = disc(layer, 82 * u, mpos, c(242, 248, 255), 3)
		D(moon, "BackgroundTransparency", 0.08)
		table.insert(ticks, function(_, t)
			local pulse = 0.5 + 0.5 * sin(t * 0.8)
			halo.base = 0.935 + 0.025 * pulse
			halo2.base = 0.905 + 0.02 * pulse
		end)

		-- Warm ambient holiday corner glows
		local gLeft = disc(layer, 340 * u, udim2FromScale(0.06, 0.96), c(216, 74, 82), 3)
		local gRight = disc(layer, 340 * u, udim2FromScale(0.94, 0.96), c(56, 172, 112), 3)
		local glIt = D(gLeft, "BackgroundTransparency", 0.94)
		local grIt = D(gRight, "BackgroundTransparency", 0.94)
		table.insert(ticks, function(_, t)
			glIt.base = 0.925 + 0.025 * sin(t * 0.55)
			grIt.base = 0.925 + 0.025 * cos(t * 0.55)
		end)
	end

	function Deco.aurora(layer)
		local cols = { { c(64,228,168), c(80,176,242) }, { c(154,104,238), c(64,224,186) } }
		for i = 1, 2 do
			local band = make("Frame", { Size = udim2New(1.5, 0, 0.26, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = layer })
			make("UIGradient", { Color = ColorSequence.new(cols[i][1], cols[i][2]), Transparency = NumberSequence.new({ kp(0, 1), kp(0.5, 0.35), kp(1, 1) }), Rotation = 90, Parent = band })
			local it = D(band, "BackgroundTransparency", 0.85)
			table.insert(FX.decoTicks, function(_, t)
				band.Position = udim2FromScale(0.5 + 0.1 * sin(t * 0.07 * fx.speed + i * 2), 0.14 + i * 0.06)
				band.Rotation = -6 + 4 * sin(t * 0.1 * fx.speed + i)
				it.base = 0.82 + 0.08 * (0.5 + 0.5 * sin(t * 0.35 + i))
			end)
		end
	end

	function Deco.ocean(layer)
		for i = 1, 5 do
			local ray = make("Frame", { Size = udim2New(0, 56 + i * 12, 1.3, 0), AnchorPoint = Vector2.new(0.5, 0), Position = udim2FromScale(i / 6, -0.1), Rotation = 18, BackgroundColor3 = c(190, 235, 255), BorderSizePixel = 0, ZIndex = 3, Parent = layer })
			make("UIGradient", { Rotation = 90, Transparency = NumberSequence.new({ kp(0, 0.2), kp(0.7, 0.85), kp(1, 1) }), Parent = ray })
			local it = D(ray, "BackgroundTransparency", 0.88)
			table.insert(FX.decoTicks, function(_, t)
				ray.Position = udim2FromScale(i / 6 + 0.025 * sin(t * 0.3 * fx.speed + i), -0.1)
				it.base = 0.86 + 0.07 * (0.5 + 0.5 * sin(t * 0.6 + i))
			end)
		end
	end

	function Deco.storm(layer)
		local fog = make("Frame", { Size = udim2New(1, 0, 0.38, 0), BackgroundColor3 = c(28, 38, 86), BorderSizePixel = 0, ZIndex = 3, Parent = layer })
		make("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(0, 1), Parent = fog })
		D(fog, "BackgroundTransparency", 0.6)
		local myGen = decoGen
		local flash = make("Frame", { Size = udim2FromScale(1, 1), BackgroundColor3 = c(200, 220, 255), BackgroundTransparency = 1, BorderSizePixel = 0, ZIndex = 6, Parent = layer })
		local nextStrike = 7 + random() * 9
		table.insert(FX.decoTicks, function(dt)
			if not fx.lightning then return end
			nextStrike -= dt
			if nextStrike > 0 then return end
			nextStrike = 8 + random() * 12
			local a = FX.alpha * fx.opacity
			if a < 0.1 then return end
			flash.BackgroundTransparency = 1 - 0.26 * a
			tween(flash, { BackgroundTransparency = 1 }, TweenInfo.new(0.32))
			task.delay(0.15, function()
				if decoGen == myGen and flash.Parent then
					flash.BackgroundTransparency = 1 - 0.18 * a
					tween(flash, { BackgroundTransparency = 1 }, TweenInfo.new(0.48))
				end
			end)
		end)
	end

	local function spawn(p, initial)
		local st = FX.style
		local z = 0.4 + random() * 0.6
		p.z = z
		local vxm, vym = (st.vx[1] + st.vx[2]) * 0.5, (st.vy[1] + st.vy[2]) * 0.5
		p.x, p.y = random(), random()
		if not initial and not st.wander then
			if abs(vxm) > abs(vym) then p.x = vxm > 0 and -0.06 or 1.06
			else p.y = vym > 0 and -0.06 or 1.06 end
		end
		p.vx = mix(st.vx[1], st.vx[2], random())
		p.vy = mix(st.vy[1], st.vy[2], random())
		p.ph = random() * 6.283
		p.fq = 0.6 + random() * 1.4
		local sz = mix(st.size[1], st.size[2], random()) * (0.55 + 0.6 * z)
		if p.isGlyph then
			p.f.TextSize = floor(sz)
			p.f.Size = udim2FromOffset(floor(sz * 2), floor(sz * 2))
			p.f.Rotation = st.norot and 0 or random(0, 360)
			if st.textColors then
				p.f.TextColor3 = fx.tint == "Theme" and ((random() < 0.6) and C("Accent") or C("Accent2")) or st.textColors[random(#st.textColors)]
			end
		else
			p.f.Size = udim2FromOffset(max(1, floor(sz + 0.5)), max(1, floor(sz * (st.stretch or 1) + 0.5)))
			local col = (fx.tint == "Theme") and ((random() < 0.6) and C("Accent") or C("Accent2")) or st.colors[random(#st.colors)]
			p.f.BackgroundColor3 = col
			if p.g then p.g.Color = col end
		end
	end

	local builtOnce = false
	local function rebuild()
		decoGen += 1
		for _, p in ipairs(FX.parts) do p.f:Destroy() end
		table.clear(FX.parts)
		bokehLayer:ClearAllChildren()
		table.clear(FX.bokehParts)
		decoLayer:ClearAllChildren()
		table.clear(FX.decoItems)
		table.clear(FX.decoTicks)
		local st = FXStyles[fx.style]
		FX.style = st
		FX.RefreshVignette()
		if not st or not fx.on then return end
		builtOnce = true

		if fx.bokeh then
			local bCount = IsMobile and 4 or 7
			for i = 1, bCount do
				local d = random(100, 210)
				local col = (fx.tint == "Theme" or not st.colors) and ((i % 2 == 0) and C("Accent") or C("Accent2")) or st.colors[(i - 1) % #st.colors + 1]
				local bf = disc(bokehLayer, d, udim2FromScale(random(), random()), col, 1)
				FX.bokehParts[i] = {
					f = bf, x = random(), y = random(),
					vx = (random() - 0.5) * 0.01, vy = (random() - 0.5) * 0.01,
					ph = random() * 6.28,
				}
			end
		end

		local count = floor((st.count or 45) * fx.density + 0.5)
		local hasGlyphs = st.glyphs ~= nil
		local hasColors = st.colors ~= nil
		for i = 1, count do
			local useGlyph = hasGlyphs and (not hasColors or (i % 3 == 0))
			local f
			if useGlyph then
				f = make("TextLabel", { BackgroundTransparency = 1, Text = st.glyphs[random(#st.glyphs)], AnchorPoint = Vector2.new(0.5, 0.5), ZIndex = 2, Parent = partLayer })
				if st.font then f.Font = st.font end
			else
				f = make("Frame", { BorderSizePixel = 0, AnchorPoint = Vector2.new(0.5, 0.5), ZIndex = 2, Parent = partLayer })
				make("UICorner", { CornerRadius = UDim.new(st.stretch and 0 or 1, 0), Parent = f })
			end
			local p = { f = f, isGlyph = useGlyph }
			if (st.glow or st.hollow) and not useGlyph then
				p.g = make("UIStroke", { Thickness = st.hollow and 1.2 or 2.5, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = f })
			end
			FX.parts[i] = p
			spawn(p, true)
		end
		if fx.deco and st.deco and Deco[st.deco] then Deco[st.deco](decoLayer) end
	end
	FX.Rebuild = rebuild

	-- Capped transient particles (prevents GC/memory spikes during rapid clicks)
	local activeTransients = 0
	local MAX_TRANSIENTS = 36

	local function shoot(A)
		if activeTransients >= MAX_TRANSIENTS then return end
		activeTransients += 1
		local x0, y0 = 0.05 + random() * 0.6, random() * 0.35
		local s = make("Frame", {
			Size = udim2FromOffset(random(70, 130), 1.5), AnchorPoint = Vector2.new(1, 0.5), Position = udim2FromScale(x0, y0),
			Rotation = 26, BorderSizePixel = 0, BackgroundColor3 = fx.tint == "Theme" and C("Accent") or WHITE,
			BackgroundTransparency = 1 - 0.85 * fx.opacity * A, ZIndex = 2, Parent = partLayer,
		})
		make("UIGradient", { Transparency = NumberSequence.new(1, 0), Parent = s })
		tween(s, { Position = udim2FromScale(x0 + 0.3, y0 + 0.15), BackgroundTransparency = 1 }, TweenInfo.new(0.75, Enum.EasingStyle.Quad, Enum.EasingDirection.In))
		task.delay(0.8, function()
			activeTransients = max(0, activeTransients - 1)
			if s.Parent then s:Destroy() end
		end)
	end

	local function dot(pos, size, col, life, to, isDiamond)
		if activeTransients >= MAX_TRANSIENTS then return end
		activeTransients += 1
		local d = make("Frame", {
			Size = udim2FromOffset(size, size), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromOffset(pos.X, pos.Y),
			Rotation = isDiamond and 45 or 0, BackgroundColor3 = col, BackgroundTransparency = 0.18, BorderSizePixel = 0, Parent = topLayer,
		})
		if isDiamond then round(d, 1) else pill(d) end
		tween(d, { Position = to and udim2FromOffset(to.X, to.Y) or d.Position, Size = udim2FromOffset(0, 0), BackgroundTransparency = 1 }, TweenInfo.new(life, Enum.EasingStyle.Quart, Enum.EasingDirection.Out))
		task.delay(life + 0.04, function()
			activeTransients = max(0, activeTransients - 1)
			if d.Parent then d:Destroy() end
		end)
	end

	local function burst(pos)
		if activeTransients >= MAX_TRANSIENTS then return end
		activeTransients += 1
		local ring = make("Frame", {
			Size = udim2FromOffset(4, 4), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromOffset(pos.X, pos.Y),
			BackgroundTransparency = 1, Parent = topLayer,
		})
		pill(ring)
		local rs = make("UIStroke", { Color = C("Accent"), Thickness = 1.3, Transparency = 0.28, Parent = ring })
		tween(ring, { Size = udim2FromOffset(40, 40) }, TweenInfo.new(0.34, Enum.EasingStyle.Quart, Enum.EasingDirection.Out))
		tween(rs, { Transparency = 1 }, TweenInfo.new(0.34, Enum.EasingStyle.Quart, Enum.EasingDirection.Out))
		task.delay(0.38, function()
			activeTransients = max(0, activeTransients - 1)
			if ring.Parent then ring:Destroy() end
		end)

		local sparkCount = IsMobile and 5 or 7
		for i = 1, sparkCount do
			local ang = (i / sparkCount) * pi * 2 + random() * 0.4
			local dist = 18 + random() * 20
			dot(pos, random(3, 5), (i % 2 == 0) and C("Accent") or C("Accent2"), 0.36, pos + Vector2.new(cos(ang) * dist, sin(ang) * dist), i % 3 == 0)
		end
	end

	connect(UserInputService.InputBegan, function(i)
		if not fx.burst or not (holder and holder.Visible) or not isPress(i) then return end
		local pos
		if i.UserInputType == Enum.UserInputType.Touch then
			pos = Vector2.new(i.Position.X, i.Position.Y) + GuiService:GetGuiInset()
		else
			pos = UserInputService:GetMouseLocation()
		end
		burst(pos)
	end)

	local clock, A, nextShoot = 0, 0, 3
	local lastM, trailAcc, trailFlip = nil, 0, false
	connect(RunService.Heartbeat, function(dt)
		clock += dt
		local open = holder and holder.Visible
		local want = fx.on and (open or not fx.menuOnly) and FXStyles[fx.style] ~= nil
		local targetA = want and 1 or 0

		if want and not builtOnce then rebuild() end

		local mLoc = (fx.trail and open) or (fx.interactive and A > 0)
		local mousePos = mLoc and UserInputService:GetMouseLocation() or nil

		if fx.trail and open and mousePos then
			trailAcc += dt
			if trailAcc >= 0.02 then
				if not lastM or (mousePos - lastM).Magnitude > 4 then
					trailAcc = 0
					lastM = mousePos
					trailFlip = not trailFlip
					dot(mousePos, 5, trailFlip and C("Accent") or C("Accent2"), 0.38, nil, trailFlip)
				end
			end
		end

		if A == 0 and targetA == 0 then return end

		A += (targetA - A) * min(1, dt / max(0.03, fx.fade * 0.35))
		if A < 0.005 and targetA == 0 then
			A = 0
			FX.alpha = 0
			root.Visible = false
			return
		end
		FX.alpha = A
		root.Visible = true

		local st = FX.style
		if not st then return end

		local vTrans = 1 - (fx.vignette and fx.vignetteStrength * A or 0)
		for i = 1, 4 do edges[i].BackgroundTransparency = vTrans end

		local spd = fx.speed
		local dtSpd = dt * spd
		local baseAlpha = fx.opacity * A

		for i = 1, #FX.bokehParts do
			local bp = FX.bokehParts[i]
			bp.x = (bp.x + bp.vx * dtSpd) % 1
			bp.y = (bp.y + bp.vy * dtSpd) % 1
			bp.f.Position = udim2FromScale(bp.x, bp.y)
			bp.f.BackgroundTransparency = clamp(1 - (0.04 + 0.025 * sin(clock * 0.65 + bp.ph)) * baseAlpha, 0.9, 1)
		end

		local V = updateVP()
		local mx, my = mousePos and (mousePos.X / max(1, V.X)) or -9, mousePos and (mousePos.Y / max(1, V.Y)) or -9

		local stSway, stSpin, stTwinkle, stWander, stFlicker, stHollow, glyphs, parts =
			st.sway, st.spin, st.twinkle, st.wander, st.flicker, st.hollow, st.glyphs, FX.parts

		for i = 1, #parts do
			local p = parts[i]
			local z = p.z
			local phase = clock * p.fq + p.ph
			local sPhase = sin(phase)
			local x = p.x + (p.vx * z + sPhase * stSway) * dtSpd
			local y = p.y + (p.vy * z + (stWander and cos(phase * 0.8) * stSway or 0)) * dtSpd

			if fx.interactive and mousePos and not st.stretch then
				local dx, dy = x - mx, y - my
				local d2 = dx * dx + dy * dy
				if d2 < 0.012 and d2 > 0.00001 then
					local d = sqrt(d2)
					local inv = (0.11 - d) * dt * 1.25
					x += (dx / d) * inv
					y += (dy / d) * inv
				end
			end

			if x > 1.08 or x < -0.08 or y > 1.08 or y < -0.08 then
				spawn(p, false)
			else
				p.x, p.y = x, y
				p.f.Position = udim2FromScale(x, y)
			end
			if stSpin then p.f.Rotation += stSpin * dtSpd * z end
			local tw = stTwinkle and (0.35 + 0.65 * abs(sPhase)) or 1
			local a = baseAlpha * tw * (0.4 + 0.6 * z)
			if p.isGlyph then
				p.f.TextTransparency = 1 - a
				if stFlicker and random() < 0.02 then p.f.Text = glyphs[random(#glyphs)] end
			elseif stHollow then
				p.f.BackgroundTransparency = 1 - a * 0.15
				if p.g then p.g.Transparency = 1 - a * 0.9 end
			else
				p.f.BackgroundTransparency = 1 - a
				if p.g then p.g.Transparency = 1 - a * 0.52 end
			end
		end

		if st.shooting then
			nextShoot -= dt
			if nextShoot <= 0 then nextShoot = 3 + random() * 4.5; shoot(A) end
		end

		local ticks = FX.decoTicks
		for i = 1, #ticks do ticks[i](dt, clock) end
		local decoItems = FX.decoItems
		for i = 1, #decoItems do
			local it = decoItems[i]
			if it.inst.Parent then it.inst[it.prop] = 1 - (1 - it.base) * baseAlpha end
		end
	end)

	reg(function()
		FX.RefreshVignette()
		if fx.tint == "Theme" then rebuild() end
	end, gui)
	if fx.on and (not fx.menuOnly or (holder and holder.Visible)) then rebuild() end

	window.SetAmbienceEnabled = function(_, on) FX.Set("on", on) end
	window.SetAmbienceStyle = function(_, n) FX.Set("style", n) end
	window.SetAmbienceOpacity = function(_, x) FX.Set("opacity", x) end
end

--------------------------------------------------------------------------------
-- HUD: Stats Bar + Keybind Panel
--------------------------------------------------------------------------------
local KeyShort = {
	LeftShift = "LShift", RightShift = "RShift", LeftControl = "LCtrl", RightControl = "RCtrl", LeftAlt = "LAlt", RightAlt = "RAlt",
	Backspace = "Bksp", Return = "Enter", CapsLock = "Caps", One = "1", Two = "2", Three = "3", Four = "4", Five = "5", Six = "6",
	Seven = "7", Eight = "8", Nine = "9", Zero = "0", Backquote = "`", Minus = "-", Equals = "=", LeftBracket = "[", RightBracket = "]",
	Semicolon = ";", Quote = "'", Comma = ",", Period = ".", Slash = "/", BackSlash = "\\",
}
local function keyText(k) return k and (KeyShort[k.Name] or k.Name) or "-" end

local Presets = {
	["Top Center"] = { Vector2.new(0.5, 0), udim2New(0.5, 0, 0, 10) },
	["Top Left"] = { Vector2.new(0, 0), udim2New(0, 10, 0, 10) },
	["Top Right"] = { Vector2.new(1, 0), udim2New(1, -10, 0, 10) },
	["Bottom Center"] = { Vector2.new(0.5, 1), udim2New(0.5, 0, 1, -10) },
}
Lib.StatsPresets = { "Top Center", "Top Left", "Top Right", "Bottom Center" }

function Hud.Build(window, cfg)
	cfg = cfg or {}
	if cfg.Image == nil or cfg.Image == "" then cfg.Image = LOGO_URL end
	local S, K = UI.stats, UI.keys
	local gui = make("ScreenGui", { Name = "VersikHUD", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 95, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	table.insert(Registry.extra, gui)
	local GOOD, WARN, BAD = c(74, 196, 128), c(232, 184, 78), c(224, 78, 84)

	local bar = make("Frame", { Name = "Stats", AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 28), AnchorPoint = Vector2.new(0.5, 0), Position = udim2New(0.5, 0, 0, 10), BorderSizePixel = 0, ZIndex = 2, Parent = gui })
	bind(bar, "BackgroundColor3", "Surface")
	round(bar, 6)
	local barStroke = outline(bar, "Stroke")
	barStroke.Transparency = 0.42
	local barScale = make("UIScale", { Parent = bar })
	make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, VerticalAlignment = Enum.VerticalAlignment.Center, Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, Parent = bar })
	make("UIPadding", { PaddingLeft = UDim.new(0, 7), PaddingRight = UDim.new(0, 10), Parent = bar })

	local segs = {}
	local function seg(id, order)
		local f = make("Frame", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 28), BackgroundTransparency = 1, LayoutOrder = order, Parent = bar })
		make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, VerticalAlignment = Enum.VerticalAlignment.Center, Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = f })
		local sep = make("Frame", { Size = udim2FromOffset(1, 12), BorderSizePixel = 0, BackgroundTransparency = 0.4, LayoutOrder = 0, Parent = f })
		bind(sep, "BackgroundColor3", "Stroke")
		segs[id] = { f = f, sep = sep }
		return f
	end
	local function txt(parent, text, order, bold, role)
		local l = make("TextLabel", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 15), BackgroundTransparency = 1, Text = text, Font = bold and BOLD or FONT, TextSize = 11, LayoutOrder = order, Parent = parent })
		bind(l, "TextColor3", role)
		return l
	end
	local function iconBox(parent) return make("Frame", { Size = udim2FromOffset(13, 13), BackgroundTransparency = 1, LayoutOrder = 1, Parent = parent }) end
	local function acc(inst) bind(inst, "BackgroundColor3", "Accent"); return inst end

	local sId = seg("id", 1)
	segs.id.sep.Visible = false
	local logo = logoTile(sId, 18, 4, cfg.Letter or "V", cfg.Image, nil, 10)
	logo.LayoutOrder = 1
	local nameL = txt(sId, LocalPlayer.DisplayName, 2, true, "Text")

	local sPing = seg("ping", 2)
	local pi = iconBox(sPing)
	local pingBars = {}
	for i, h in ipairs({ 4, 7, 11 }) do
		local b = acc(make("Frame", { Size = udim2FromOffset(2, h), Position = udim2FromOffset((i - 1) * 4 + 1, 13 - h), BorderSizePixel = 0, Parent = pi }))
		make("UICorner", { CornerRadius = UDim.new(0, 1), Parent = b })
		pingBars[i] = b
	end
	local pingV = txt(sPing, "--", 2, true, "Text")
	txt(sPing, "ms", 3, false, "SubText")

	local sFps = seg("fps", 3)
	local fi = iconBox(sFps)
	local ring = make("Frame", { Size = udim2FromOffset(12, 12), Position = udim2FromOffset(0, 1), BackgroundTransparency = 1, Parent = fi })
	pill(ring)
	outline(ring, "Accent", 1.4)
	local needle = acc(make("Frame", { Size = udim2FromOffset(1.5, 4), AnchorPoint = Vector2.new(0.5, 1), Position = udim2FromScale(0.5, 0.55), Rotation = 40, BorderSizePixel = 0, Parent = ring }))
	local fpsV = txt(sFps, "--", 2, true, "Text")
	txt(sFps, "fps", 3, false, "SubText")

	local sPl = seg("players", 4)
	local pli = iconBox(sPl)
	pill(acc(make("Frame", { Size = udim2FromOffset(5, 5), Position = udim2FromOffset(4, 1), BorderSizePixel = 0, Parent = pli })))
	local pbody = acc(make("Frame", { Size = udim2FromOffset(9, 5), Position = udim2FromOffset(2, 7), BorderSizePixel = 0, Parent = pli }))
	make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = pbody })
	local plV = txt(sPl, "--", 2, true, "Text")
	txt(sPl, "players", 3, false, "SubText")

	local sTime = seg("time", 5)
	local tiBox = iconBox(sTime)
	local clockRing = make("Frame", { Size = udim2FromOffset(12, 12), Position = udim2FromOffset(0, 1), BackgroundTransparency = 1, Parent = tiBox })
	pill(clockRing)
	outline(clockRing, "Accent", 1.4)
	local hand = acc(make("Frame", { Size = udim2FromOffset(1.5, 4), AnchorPoint = Vector2.new(0.5, 1), Position = udim2FromScale(0.5, 0.55), BorderSizePixel = 0, Parent = clockRing }))
	local timeV = txt(sTime, "--:--", 2, true, "Text")

	local ORDER = { "id", "ping", "fps", "players", "time" }
	local function applyStats()
		logo.Visible, nameL.Visible = S.logo, S.name
		local vis = { id = S.logo or S.name, ping = S.ping, fps = S.fps, players = S.players, time = S.time }
		local first = true
		for _, id in ipairs(ORDER) do
			local sg = segs[id]
			sg.f.Visible = vis[id]
			if id ~= "id" then sg.sep.Visible = vis[id] and not first end
			if vis[id] then first = false end
		end
		bar.Visible = S.on
		bar.BackgroundTransparency = 1 - S.opacity
		barScale.Scale = S.scale
	end
	local function placeStats(instant)
		local p = Presets[S.preset] or Presets["Top Center"]
		bar.AnchorPoint = p[1]
		if instant then bar.Position = p[2] else tween(bar, { Position = p[2] }, SETTLE) end
	end
	makeDraggable(bar, bar)

	local acct, frames = 0, 0
	connect(RunService.Heartbeat, function(dt)
		if not bar.Visible then return end
		acct += dt
		frames += 1
		if acct < 0.5 then return end
		local f = floor(frames / acct + 0.5)
		acct, frames = 0, 0
		local ok, p = pcall(function() return StatsService.Network.ServerStatsItem["Data Ping"]:GetValue() end)
		local ping = ok and floor(p) or 0
		pingV.Text = ok and tostring(ping) or "--"
		fpsV.Text = tostring(f)
		plV.Text = tostring(#Players:GetPlayers())
		timeV.Text = os.date("%H:%M")
		local now = os.date("*t")
		hand.Rotation = (now.min / 60) * 360
		tween(needle, { Rotation = -120 + clamp(f / 120, 0, 1) * 240 }, SLOW)
		local level = ping <= 100 and 3 or (ping <= 200 and 2 or 1)
		for i, b in ipairs(pingBars) do b.BackgroundTransparency = (ok and i > level) and 0.7 or 0 end
		if S.quality then
			pingV.TextColor3 = ping <= 100 and GOOD or (ping <= 200 and WARN or BAD)
			fpsV.TextColor3 = f >= 55 and GOOD or (f >= 30 and WARN or BAD)
		else
			pingV.TextColor3, fpsV.TextColor3 = C("Text"), C("Text")
		end
	end)

	local panel = make("Frame", { Name = "Keybinds", Size = udim2FromOffset(210, 160), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 14, 0.5, 0), BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 2, Parent = gui })
	bind(panel, "BackgroundColor3", "Surface")
	round(panel, 6)
	local pStroke = outline(panel, "Stroke")
	pStroke.Transparency = 0.42
	local panelScale = make("UIScale", { Parent = panel })

	local header = make("Frame", { Size = udim2New(1, 0, 0, 30), BackgroundTransparency = 1, Parent = panel })
	label(header, "KEYBINDS", { Font = BOLD, Size = 9, Role = "SubText", Box = udim2New(1, -54, 1, 0), Pos = udim2FromOffset(10, 0) })
	local badge = make("TextButton", { Size = udim2FromOffset(24, 16), Position = udim2New(1, -32, 0, 7), Text = "0", Font = FONT, TextSize = 10, AutoButtonColor = false, BorderSizePixel = 0, Parent = header })
	bind(badge, "BackgroundColor3", "Element")
	bind(badge, "TextColor3", "SubText")
	round(badge, 4)
	local bst = outline(badge, "Stroke")
	bst.Transparency = 0.5
	local divider = make("Frame", { Size = udim2New(1, 0, 0, 1), Position = udim2FromOffset(0, 30), BorderSizePixel = 0, BackgroundTransparency = 0.45, Parent = panel })
	bind(divider, "BackgroundColor3", "Stroke")
	makeDraggable(header, panel)

	local list = make("ScrollingFrame", { Size = udim2New(1, -10, 0, 90), Position = udim2FromOffset(5, 35), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = panel })
	bind(list, "ScrollBarImageColor3", "Stroke")
	make("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder, Parent = list })

	local rows = {}
	local function relayout(instant)
		local shown = 0
		for _, r in ipairs(rows) do
			local vis = r.kind == "ui" or K.showUnbound or (r.h and r.h.key ~= nil)
			r.f.Visible = vis
			if vis then shown += 1 end
		end
		badge.Text = tostring(#rows)
		local h = min(shown, K.maxRows) * 27
		list.Visible = not K.collapsed
		divider.Visible = not K.collapsed
		list.Size = udim2New(1, -10, 0, h)
		local targetSize = udim2FromOffset(210, K.collapsed and 30 or (40 + h))
		if instant then panel.Size = targetSize else tween(panel, { Size = targetSize }, SETTLE) end
		panel.Visible = K.on
		panel.BackgroundTransparency = 1 - K.opacity
		panelScale.Scale = K.scale
	end
	badge.MouseButton1Click:Connect(function() K.collapsed = not K.collapsed; relayout(false); saveSoon() end)

	local function listenKey(b, o)
		if State.Listening then return end
		State.Listening = true
		b.Text = "..."
		local con
		local function stop()
			if con and con.Connected then con:Disconnect() end
			task.defer(function() State.Listening = false end)
			if b.Parent then b.Text = keyText(o.getKey()) end
		end
		con = UserInputService.InputBegan:Connect(function(i)
			if i.UserInputType ~= Enum.UserInputType.Keyboard then return end
			if i.KeyCode == Enum.KeyCode.Escape then return stop() end
			if i.KeyCode == Enum.KeyCode.Backspace or i.KeyCode == Enum.KeyCode.Delete then
				if o.kind ~= "ui" then o.setKey(nil) end
				return stop()
			end
			o.setKey(i.KeyCode)
			stop()
		end)
		table.insert(conns, con)
		task.delay(8, function() if con and con.Connected then stop() end end)
	end

	local function addRow(o)
		local f = make("Frame", { Size = udim2New(1, 0, 0, 24), BorderSizePixel = 0, LayoutOrder = #rows + 1, Parent = list })
		bind(f, "BackgroundColor3", "Element")
		round(f, 4)
		local lb = label(f, o.name, { Size = 11, Box = udim2New(1, -90, 1, 0), Pos = udim2FromOffset(7, 0) })
		lb.TextTruncate = Enum.TextTruncate.AtEnd
		local ctrl = make("Frame", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 18), AnchorPoint = Vector2.new(1, 0.5), Position = udim2New(1, -4, 0.5, 0), BackgroundTransparency = 1, Parent = f })
		make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, VerticalAlignment = Enum.VerticalAlignment.Center, Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = ctrl })

		local function chip(text, order, accent)
			local b = make("TextButton", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 18), Text = text, Font = FONT, TextSize = 10, AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = order, Parent = ctrl })
			bind(b, "BackgroundColor3", "Background")
			bind(b, "TextColor3", accent and "Accent" or "SubText")
			round(b, 4)
			local cst = outline(b, "Stroke", 1)
			cst.Transparency = 0.55
			make("UIPadding", { PaddingLeft = UDim.new(0, 5), PaddingRight = UDim.new(0, 5), Parent = b })
			make("UISizeConstraint", { MinSize = Vector2.new(22, 18), Parent = b })
			b.MouseEnter:Connect(function() tween(b, { BackgroundColor3 = C("Hover") }, FAST) end)
			b.MouseLeave:Connect(function() tween(b, { BackgroundColor3 = C("Background") }, FAST) end)
			return b
		end

		local row = { f = f, kind = o.kind, h = o.h }
		local setOn
		if o.kind == "toggle" then
			local tr = make("Frame", { Size = udim2FromOffset(26, 13), BorderSizePixel = 0, LayoutOrder = 1, Parent = ctrl })
			pill(tr)
			local kn = make("Frame", { Size = udim2FromOffset(9, 9), Position = udim2FromOffset(2, 2), BackgroundColor3 = c(245, 245, 250), BorderSizePixel = 0, Parent = tr })
			pill(kn)
			local on = false
			local function paintT(t) tween(tr, { BackgroundColor3 = on and C("Accent") or C("Stroke") }, t) end
			reg(paintT, tr)
			function setOn(v)
				on = v and true or false
				paintT(FAST)
				tween(kn, { Position = on and udim2FromOffset(15, 2) or udim2FromOffset(2, 2) }, PRESS)
			end
			make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", Parent = tr }).MouseButton1Click:Connect(function()
				if o.h and o.h.Set then o.h.Set(not o.h.state) end
			end)
		end
		local kb = chip(keyText(o.getKey()), 2)
		kb.MouseButton1Click:Connect(function() listenKey(kb, o) end)
		if o.kind ~= "toggle" then chip("Run", 3, true).MouseButton1Click:Connect(o.run) end
		row.refresh = function() kb.Text = keyText(o.getKey()) end
		row.setOn = setOn
		table.insert(rows, row)
		return row
	end

	local winKey = cfg.Key or Enum.KeyCode.RightShift
	if K.menu ~= "" then
		local ok, k = pcall(function() return Enum.KeyCode[K.menu] end)
		if ok and k then winKey = k; window:SetKey(k) end
	end
	local uiRow
	local origSetKey = window.SetKey
	local function setMenuKey(k)
		winKey = k
		origSetKey(window, k)
		K.menu = k.Name
		if uiRow then uiRow.refresh() end
		saveSoon()
	end
	window.SetKey = function(_, k) setMenuKey(k) end
	uiRow = addRow({ name = "Toggle UI Key", kind = "ui", getKey = function() return winKey end, setKey = setMenuKey, run = function() window:Toggle() end })

	function Hud.addFeature(h)
		local def = h.Def
		local isBtn = def.Kind == "button"
		local row
		row = addRow({
			name = def.Name, kind = isBtn and "button" or "toggle", h = h,
			getKey = function() return h.key end,
			setKey = function(k)
				if k then
					for _, r in ipairs(rows) do
						if r.h and r.h ~= h and r.h.key == k then r.h.key = nil; r.refresh() end
					end
				end
				h.key = k
				row.refresh()
				relayout(false)
				saveSoon()
			end,
			run = function() if h.Run then h.Run() end end,
		})
		if row.setOn then row.setOn(h.state); table.insert(h.sync, row.setOn) end
		relayout(false)
	end

	connect(UserInputService.InputBegan, function(i, processed)
		if processed or State.Listening or i.UserInputType ~= Enum.UserInputType.Keyboard then return end
		for _, h in pairs(Registry.built) do
			if h.key and h.key == i.KeyCode then
				if h.Run then h.Run() elseif h.Set then h.Set(not h.state) end
			end
		end
	end)

	function Hud.SetStat(k, v) S[k] = v; if k == "preset" then placeStats(false) end; applyStats(); saveSoon() end
	function Hud.SetKeys(k, v) K[k] = v; relayout(false); saveSoon() end
	function Hud.ResetStats() placeStats(false) end
	function Hud.ResetKeys() tween(panel, { Position = udim2New(0, 14, 0.5, 0) }, SETTLE) end

	applyStats()
	placeStats(true)
	relayout(true)
end

--------------------------------------------------------------------------------
-- Discord & Credits Tab
--------------------------------------------------------------------------------
local function joinDiscord(Window)
	local req = (syn and syn.request) or http_request or request
	if not IsMobile and req then
		pcall(req, {
			Url = "http://127.0.0.1:6463/rpc?v=1",
			Method = "POST",
			Headers = { ["Content-Type"] = "application/json", ["Origin"] = "https://discord.com" },
			Body = HttpService:JSONEncode({ cmd = "INVITE_BROWSER", args = { code = DISCORD_CODE }, nonce = HttpService:GenerateGUID(false) }),
		})
	end
	local copy = setclipboard or toclipboard or (Clipboard and Clipboard.set)
	if typeof(copy) == "function" then
		pcall(copy, DISCORD_URL)
		if Window then Window:Notify("Discord", "Invite link copied: " .. DISCORD_URL, 3.5, "Success") end
	else
		if Window then Window:Notify("Discord", "Join us at: " .. DISCORD_URL, 4.5, "Info") end
	end
end

function Lib:BuildDiscord()
	local Window = Registry.window
	if not Window or Registry._discordBuilt then return end
	Registry._discordBuilt = true

	local tab = Window:AddTab("Credits", "★")
	local discSec = tab:AddSection("Discord Server", "Left")

	local banner = make("Frame", { Size = udim2New(1, 0, 0, 96), BorderSizePixel = 0, LayoutOrder = nextOrder(discSec.Frame), Parent = discSec.Frame })
	bind(banner, "BackgroundColor3", "Element")
	round(banner, 6)
	local bst = outline(banner, "Stroke")
	bst.Transparency = 0.45
	make("UIGradient", {
		Rotation = 25,
		Color = ColorSequence.new(c(88, 101, 242), WHITE),
		Transparency = NumberSequence.new({ kp(0, 0.78), kp(1, 0.96) }),
		Parent = banner,
	})
	logoTile(banner, 36, 7, "V", LOGO_URL, udim2FromOffset(12, 10), 18)
	label(banner, "Versik Official Discord", { Font = BOLD, Size = 13, Box = udim2New(1, -60, 0, 17), Pos = udim2FromOffset(56, 10) })
	label(banner, "Updates  ·  Scripts  ·  Support  ·  Giveaways", { Size = 10, Role = "SubText", Box = udim2New(1, -60, 0, 14), Pos = udim2FromOffset(56, 27) })

	local joinBtn = make("TextButton", {
		Size = udim2New(1, -24, 0, 30), Position = udim2FromOffset(12, 56),
		BackgroundColor3 = c(88, 101, 242), Text = "Join Discord Server  ·  discord.gg/" .. DISCORD_CODE,
		Font = BOLD, TextSize = 11, TextColor3 = WHITE, AutoButtonColor = false, BorderSizePixel = 0, Parent = banner,
	})
	round(joinBtn, 5)
	joinBtn.MouseEnter:Connect(function() tween(joinBtn, { BackgroundColor3 = c(102, 114, 248) }, FAST) end)
	joinBtn.MouseLeave:Connect(function() tween(joinBtn, { BackgroundColor3 = c(88, 101, 242) }, FAST) end)
	joinBtn.MouseButton1Click:Connect(function() ripple(banner); joinDiscord(Window) end)
	indexItem(discSec, banner, "discord server join " .. DISCORD_URL)

	discSec:AddButton({ Name = "Copy Invite Link", Desc = DISCORD_URL, Callback = function() joinDiscord(Window) end })

	local leadSec = tab:AddSection("Leadership", "Left")
	leadSec:AddProfile({ Username = CREDITS_DATA.Founder.Name, Role = CREDITS_DATA.Founder.Role, Badge = CREDITS_DATA.Founder.Badge, Color = CREDITS_DATA.Founder.Color })
	leadSec:AddProfile({ Username = CREDITS_DATA.CoFounder.Name, Role = CREDITS_DATA.CoFounder.Role, Badge = CREDITS_DATA.CoFounder.Badge, Color = CREDITS_DATA.CoFounder.Color })

	local testSec = tab:AddSection("Quality Assurance", "Right")
	for _, tester in ipairs(CREDITS_DATA.Testers) do
		testSec:AddProfile({ Username = tester.Name, Role = tester.Role, Badge = tester.Badge, Color = tester.Color })
	end

	local infoSec = tab:AddSection("About Versik", "Right")
	infoSec:AddCard({
		Title = "Versik  ·  v" .. Lib.Version,
		Body = ("Edition: Winter Noel\nDevice Mode: %s\nClick any profile card to copy their username."):format(IsMobile and "Mobile (Touch Optimized)" or "Desktop (Keyboard & Mouse)"),
	})
end

--------------------------------------------------------------------------------
-- Custom Theme Studio
--------------------------------------------------------------------------------
local function buildThemeStudio(lookTab, Window, themeDD)
	local studio = lookTab:AddSection("Custom Theme Studio", "Right")
	studio:AddLabel("Tune every UI color role, save presets, or share theme JSON codes.")

	local draftName = "My Theme"
	local draft = {}
	local pickers = {}

	local function loadIntoDraft(srcTheme)
		local src = srcTheme or Themes[State.Theme] or Themes["Winter Noel"]
		for _, role in ipairs(THEME_ROLES) do
			draft[role] = src[role] or Themes["Winter Noel"][role]
			if pickers[role] then pickers[role].Set(draft[role], true) end
		end
	end
	loadIntoDraft(Themes[State.Theme])

	local livePreview = true
	local function applyLiveDraft()
		if not livePreview then return end
		Themes["__LivePreview"] = table.clone(draft)
		State.Theme = "__LivePreview"
		if UI.look.customAccent then
			State.Accent, State.BaseAccent = nil, nil
			UI.look.customAccent = false
		end
		Window:RefreshTheme(true)
	end

	local nameBox = studio:AddTextbox({
		Name = "Theme name", Default = draftName, Placeholder = "My Theme", MaxLength = 24,
		Callback = function(t) draftName = (t ~= "" and t) or "My Theme" end,
	})
	studio:AddToggle({ Name = "Live preview", Desc = "Apply color changes immediately", Default = true, Callback = function(v) livePreview = v end })

	local roleLabels = {
		Background = "Window Background", Surface = "Sidebar & Surface", Element = "Control Fill",
		Hover = "Hover Fill", Stroke = "Borders & Dividers", Accent = "Primary Accent",
		Accent2 = "Secondary Accent", Text = "Primary Text", SubText = "Muted Text",
	}
	for _, role in ipairs(THEME_ROLES) do
		pickers[role] = studio:AddColorPicker({
			Name = roleLabels[role] or role, Default = draft[role],
			Callback = function(col) draft[role] = col; applyLiveDraft() end,
		})
	end

	local function customNamesList()
		local list = {}
		for k in pairs(CustomThemes) do table.insert(list, k) end
		table.sort(list)
		return list
	end

	local savedDD
	local function refreshThemeLists(selectName)
		themeDD.Refresh(Lib.ThemeNames, true)
		if selectName then themeDD.Set(selectName, true) end
		if savedDD then
			local cl = customNamesList()
			savedDD.Refresh(#cl > 0 and cl or { "(No saved themes)" }, false)
		end
	end

	studio:AddDivider("Actions & Presets")
	studio:AddButton({
		Name = "Copy from active theme",
		Callback = function()
			loadIntoDraft(Themes[State.Theme] or Themes["Winter Noel"])
			Window:Notify("Theme Studio", "Loaded colors from current theme.", 2.2, "Info")
		end,
	})
	studio:AddButton({
		Name = "Generate dark palette",
		Callback = function()
			local h = random()
			local h2 = (h + 0.08 + random() * 0.12) % 1
			loadIntoDraft(theme(
				Color3.fromHSV(h, 0.32, 0.07), Color3.fromHSV(h, 0.30, 0.11), Color3.fromHSV(h, 0.28, 0.16),
				Color3.fromHSV(h, 0.26, 0.22), Color3.fromHSV(h, 0.26, 0.34), Color3.fromHSV(h, 0.68, 0.96),
				Color3.fromHSV(h, 0.05, 0.96), Color3.fromHSV(h, 0.14, 0.68), Color3.fromHSV(h2, 0.70, 0.96)
			))
			applyLiveDraft()
		end,
	})
	studio:AddButton({
		Name = "Save & apply theme",
		Callback = function()
			local clean = (nameBox.Get() or draftName):gsub("^%s+", ""):gsub("%s+$", "")
			if clean == "" or clean == "__LivePreview" then clean = "Custom Theme" end
			if BuiltInThemes[clean] then clean = clean .. " (Custom)"; nameBox.Set(clean) end
			Lib:AddTheme(clean, table.clone(draft), true)
			refreshThemeLists(clean)
			Window:SetTheme(clean)
			Lib:SaveConfig()
			Window:Notify("Theme Studio", "Saved '" .. clean .. "'.", 2.6, "Success")
		end,
	})

	local initCustom = customNamesList()
	savedDD = studio:AddDropdown({
		Name = "Saved custom",
		Options = #initCustom > 0 and initCustom or { "(No saved themes)" },
		Callback = function(sel)
			if CustomThemes[sel] then
				nameBox.Set(sel); draftName = sel; loadIntoDraft(CustomThemes[sel]); Window:SetTheme(sel)
			end
		end,
	})
	studio:AddButton({
		Name = "Delete selected custom",
		Callback = function()
			local sel = savedDD.Get()
			if sel and CustomThemes[sel] then
				Lib:RemoveCustomTheme(sel); refreshThemeLists(State.Theme)
				Window:Notify("Theme Studio", "Deleted '" .. sel .. "'.", 2.4, "Warning")
			end
		end,
	})

	local importCode = ""
	local codeBox = studio:AddTextbox({ Name = "Share code", Placeholder = "Paste theme JSON...", Callback = function(t) importCode = t end })
	studio:AddButton({
		Name = "Export to clipboard",
		Callback = function()
			local payload = HttpService:JSONEncode({ name = nameBox.Get() or draftName, colors = serializeTheme(draft) })
			codeBox.Set(payload)
			local copy = setclipboard or toclipboard or (Clipboard and Clipboard.set)
			if typeof(copy) == "function" then
				pcall(copy, payload)
				Window:Notify("Theme Studio", "Theme JSON copied.", 2.6, "Success")
			end
		end,
	})
	studio:AddButton({
		Name = "Import from code",
		Callback = function()
			local raw = codeBox.Get()
			if not raw or raw == "" then raw = importCode end
			local ok, decoded = pcall(function() return HttpService:JSONDecode(raw or "") end)
			if not ok or type(decoded) ~= "table" then return Window:Notify("Theme Studio", "Invalid theme code.", 2.6, "Error") end
			local parsed = deserializeTheme(decoded.colors or decoded)
			if not parsed then return Window:Notify("Theme Studio", "Could not parse colors.", 2.6, "Error") end
			if type(decoded.name) == "string" and decoded.name ~= "" then draftName = decoded.name; nameBox.Set(draftName) end
			loadIntoDraft(parsed); applyLiveDraft()
			Window:Notify("Theme Studio", "Imported into studio.", 2.6, "Success")
		end,
	})
end

--------------------------------------------------------------------------------
-- Appearance Tab
--------------------------------------------------------------------------------
function Lib:BuildAppearance()
	local Window = Registry.window
	local look = Window:AddTab("Appearance", "⚙")
	local F, S, K, L = UI.fx, UI.stats, UI.keys, UI.look
	local function pct(x) return floor(x * 100 + 0.5) end

	local colors = look:AddSection("Theme & Colors", "Left")
	local themeDD = colors:AddDropdown({ Name = "Theme", Options = Lib.ThemeNames, Default = State.Theme, Search = true, Callback = function(n) Window:SetTheme(n) end })
	colors:AddThemeGallery({ Callback = function(n) Window:SetTheme(n) end })
	Window:OnThemeChanged(function(n) themeDD.Set(n, true) end)
	local useCustom = State.BaseAccent ~= nil
	local customColor = State.BaseAccent or C("Accent")
	colors:AddToggle({ Name = "Custom accent override", Default = useCustom, Callback = function(on) useCustom = on; Window:SetAccent(on and customColor or nil) end })
	colors:AddColorPicker({ Name = "Accent color", Default = customColor, Callback = function(col) customColor = col; if useCustom then Window:SetAccent(col) end end })
	colors:AddToggle({ Name = "Rainbow accent", Default = L.rainbow, Callback = function(v) Window:SetRainbow(v) end })
	colors:AddSlider({ Name = "Rainbow speed", Min = 10, Max = 300, Default = pct(L.rainbowSpeed), Step = 10, Suffix = "%", Callback = function(v) L.rainbowSpeed = v / 100; saveSoon() end })

	local winSec = look:AddSection("Window & Holiday Trim", "Left")
	winSec:AddToggle({ Name = "Fairy lights trim", Desc = "Warm twinkling bulbs along the top bar", Default = L.lights, Callback = function(v) Window:SetHolidayTrim(v, nil) end })
	winSec:AddToggle({ Name = "Frosted snow cap", Desc = "Subtle snow highlight across the top edge", Default = L.snowCap, Callback = function(v) Window:SetHolidayTrim(nil, v) end })
	winSec:AddToggle({ Name = "Fade when moving", Desc = "Translucent window while walking", Default = L.moveFade, Callback = function(v) Window:SetMoveFade(v) end })
	winSec:AddSlider({ Name = "Move fade amount", Min = 10, Max = 80, Default = pct(L.moveFadeAmount), Step = 5, Suffix = "%", Callback = function(v) Window:SetMoveFadeAmount(v / 100) end })
	winSec:AddSlider({ Name = "Window opacity", Min = 35, Max = 100, Default = pct(L.opacity), Suffix = "%", Callback = function(v) Window:SetOpacity(v / 100) end })
	winSec:AddSlider({ Name = "Roundness", Min = 0, Max = 150, Default = pct(L.rounding), Step = 5, Suffix = "%", Callback = function(v) Window:SetRounding(v / 100) end })
	winSec:AddSlider({ Name = "UI scale", Min = 60, Max = 150, Default = pct(L.scale), Step = 5, Suffix = "%", Callback = function(v) Window:SetScale(v / 100) end })
	winSec:AddToggle({ Name = "Animated border", Desc = "Spinning dual-accent border", Default = L.border, Callback = function(v) Window:SetBorder(v) end })
	winSec:AddToggle({ Name = "Ambient glow", Default = L.glow, Callback = function(v) Window:SetGlow(v) end })
	winSec:AddToggle({ Name = "Hover sheen & beam", Default = L.shimmer, Callback = function(v) Window:SetShimmer(v) end })
	winSec:AddToggle({ Name = "Background blur", Default = L.blur, Callback = function(v) Window:SetBlur(v) end })
	winSec:AddToggle({ Name = "Click ripples", Default = L.ripple, Callback = function(v) Window:SetRipple(v) end })
	if not IsMobile then
		local menuKey = Enum.KeyCode.RightShift
		if K.menu ~= "" then
			local ok, k = pcall(function() return Enum.KeyCode[K.menu] end)
			if ok and k then menuKey = k end
		end
		winSec:AddKeybind({ Name = "Toggle menu", Default = menuKey, Callback = function(k) Window:SetKey(k) end })
	end

	local vSec = look:AddSection("Corner Watermark", "Left")
	vSec:AddToggle({ Name = "Show watermark 'V'", Default = L.vBg, Callback = function(v) Window:SetVBackdrop(v, nil, nil, nil) end })
	vSec:AddDropdown({ Name = "Style", Options = Lib.VBgStyles, Default = L.vBgStyle, Callback = function(st) Window:SetVBackdrop(nil, st, nil, nil) end })
	vSec:AddSlider({ Name = "Opacity", Min = 5, Max = 100, Default = pct(L.vBgOpacity), Step = 5, Suffix = "%", Callback = function(v) Window:SetVBackdrop(nil, nil, v / 100, nil) end })
	vSec:AddToggle({ Name = "Animate watermark", Default = L.vBgAnim, Callback = function(v) Window:SetVBackdrop(nil, nil, nil, v) end })

	local statSec = look:AddSection("Stats Bar", "Left")
	statSec:AddToggle({ Name = "Show stats bar", Default = S.on, Callback = function(v) Hud.SetStat("on", v) end })
	statSec:AddToggle({ Name = "Logo", Default = S.logo, Callback = function(v) Hud.SetStat("logo", v) end })
	statSec:AddToggle({ Name = "Username", Default = S.name, Callback = function(v) Hud.SetStat("name", v) end })
	statSec:AddToggle({ Name = "Ping", Default = S.ping, Callback = function(v) Hud.SetStat("ping", v) end })
	statSec:AddToggle({ Name = "FPS", Default = S.fps, Callback = function(v) Hud.SetStat("fps", v) end })
	statSec:AddToggle({ Name = "Player count", Default = S.players, Callback = function(v) Hud.SetStat("players", v) end })
	statSec:AddToggle({ Name = "Clock", Default = S.time, Callback = function(v) Hud.SetStat("time", v) end })
	statSec:AddToggle({ Name = "Color by quality", Default = S.quality, Callback = function(v) Hud.SetStat("quality", v) end })
	statSec:AddSlider({ Name = "Scale", Min = 60, Max = 160, Default = pct(S.scale), Step = 5, Suffix = "%", Callback = function(v) Hud.SetStat("scale", v / 100) end })
	statSec:AddSlider({ Name = "Opacity", Min = 20, Max = 100, Default = pct(S.opacity), Step = 5, Suffix = "%", Callback = function(v) Hud.SetStat("opacity", v / 100) end })
	statSec:AddDropdown({ Name = "Position", Options = Lib.StatsPresets, Default = S.preset, Callback = function(n) Hud.SetStat("preset", n) end })
	statSec:AddButton({ Name = "Reset position", Callback = function() Hud.ResetStats() end })

	if not IsMobile then
		local keySec = look:AddSection("Keybind Panel", "Left")
		keySec:AddToggle({ Name = "Show keybind panel", Default = K.on, Callback = function(v) Hud.SetKeys("on", v) end })
		keySec:AddToggle({ Name = "Show unbound", Default = K.showUnbound, Callback = function(v) Hud.SetKeys("showUnbound", v) end })
		keySec:AddSlider({ Name = "Visible rows", Min = 4, Max = 16, Default = K.maxRows, Callback = function(v) Hud.SetKeys("maxRows", v) end })
		keySec:AddSlider({ Name = "Scale", Min = 60, Max = 150, Default = pct(K.scale), Step = 5, Suffix = "%", Callback = function(v) Hud.SetKeys("scale", v / 100) end })
		keySec:AddSlider({ Name = "Opacity", Min = 20, Max = 100, Default = pct(K.opacity), Step = 5, Suffix = "%", Callback = function(v) Hud.SetKeys("opacity", v / 100) end })
		keySec:AddButton({ Name = "Reset position", Callback = function() Hud.ResetKeys() end })
	end

	buildThemeStudio(look, Window, themeDD)

	local fxSec = look:AddSection("Screen Effects", "Right")
	fxSec:AddToggle({ Name = "Enable effects", Default = F.on, Callback = function(v) FX.Set("on", v) end })
	fxSec:AddToggle({ Name = "Only while open", Default = F.menuOnly, Callback = function(v) FX.Set("menuOnly", v) end })
	fxSec:AddDropdown({ Name = "Style", Options = Lib.StyleNames, Default = F.style, Search = true, Callback = function(n) FX.Set("style", n) end })
	fxSec:AddDropdown({ Name = "Colors", Options = { "Style", "Theme" }, Default = F.tint, Callback = function(n) FX.Set("tint", n) end })
	fxSec:AddSlider({ Name = "Opacity", Min = 0, Max = 100, Default = pct(F.opacity), Suffix = "%", Callback = function(v) FX.Set("opacity", v / 100) end })
	fxSec:AddSlider({ Name = "Density", Min = 20, Max = 250, Default = pct(F.density), Step = 10, Suffix = "%", Callback = function(v) FX.Set("density", v / 100) end })
	fxSec:AddSlider({ Name = "Speed", Min = 20, Max = 250, Default = pct(F.speed), Step = 10, Suffix = "%", Callback = function(v) FX.Set("speed", v / 100) end })
	fxSec:AddToggle({ Name = "Ambient bokeh orbs", Default = F.bokeh, Callback = function(v) FX.Set("bokeh", v) end })
	if not IsMobile then
		fxSec:AddToggle({ Name = "Interactive particles", Default = F.interactive, Callback = function(v) FX.Set("interactive", v) end })
	end
	fxSec:AddToggle({ Name = "Backdrop decorations", Default = F.deco, Callback = function(v) FX.Set("deco", v) end })
	fxSec:AddToggle({ Name = "Lightning flashes", Default = F.lightning, Callback = function(v) FX.Set("lightning", v) end })
	fxSec:AddToggle({ Name = "Vignette", Default = F.vignette, Callback = function(v) FX.Set("vignette", v) end })
	fxSec:AddSlider({ Name = "Vignette strength", Min = 0, Max = 100, Default = pct(F.vignetteStrength), Suffix = "%", Callback = function(v) FX.Set("vignetteStrength", v / 100) end })

	local cursorSec = look:AddSection("Cursor Effects", "Right")
	if not IsMobile then
		cursorSec:AddToggle({ Name = "Cursor trail", Default = F.trail, Callback = function(v) FX.Set("trail", v) end })
	end
	cursorSec:AddToggle({ Name = "Click shockwave", Default = F.burst, Callback = function(v) FX.Set("burst", v) end })

	local launcherSec = look:AddSection("Launcher", "Right")
	local lLetter, lSize = "V", Lib.IsMobile and 48 or 42
	launcherSec:AddTextbox({ Name = "Letter", Default = "V", Placeholder = "V", MaxLength = 2, Callback = function(t)
		if t ~= "" then lLetter = t; Window:SetLauncher(lLetter, lSize) end
	end })
	launcherSec:AddSlider({ Name = "Size", Min = 34, Max = 80, Default = lSize, Suffix = "px", Callback = function(v)
		lSize = v
		Window:SetLauncher(lLetter, lSize)
	end })
	launcherSec:AddButton({ Name = "Minimize to launcher", Desc = "Collapse the hub into the draggable launcher", Callback = function() Window:SetVisible(false) end })

	local cfgSec = look:AddSection("Config", "Right")
	cfgSec:AddToggle({ Name = "Auto save", Desc = "Saves to " .. CONFIG_FILE, Default = Lib.AutoSave, Callback = function(v) Lib.AutoSave = v end })
	cfgSec:AddButton({ Name = "Save now", Callback = function()
		Lib:SaveConfig()
		Window:Notify("Config", canFile() and "Settings saved." or "No file access in executor.", 2.6, canFile() and "Success" or "Warning")
	end })
	cfgSec:AddButton({ Name = "Test notifications", Callback = function()
		Window:Notify("Info", "Holiday theme active.", 2.6, "Info")
		task.delay(0.2, function() Window:Notify("Success", "Everything looks clean.", 2.6, "Success") end)
		task.delay(0.4, function() Window:Notify("Warning", "Watch your cooldowns.", 2.6, "Warning") end)
		task.delay(0.6, function() Window:Notify("Error", "Something went wrong.", 2.6, "Error") end)
	end })

	self:BuildDiscord()
end

--------------------------------------------------------------------------------
-- Feature Registry
--------------------------------------------------------------------------------
function Lib:Notify(title, msg, dur, kind)
	if Registry.window then return Registry.window:Notify(title, msg, dur, kind) end
end

local function sectionFor(def)
	local tab = Registry.tabs[def.Tab]
	if not tab then
		tab = Registry.window:AddTab(def.Tab, def.TabIcon)
		Registry.tabs[def.Tab] = tab
	end
	local key = def.Tab .. "|" .. def.Section
	local sec = Registry.sections[key]
	if not sec then
		sec = tab:AddSection(def.Section, def.Side or "Left")
		Registry.sections[key] = sec
	end
	return sec
end

local SettingDefaults = {
	Slider   = function(o) return o.Min or 0 end,
	Dropdown = function(o) if o.Multi then return {} end return o.Options and o.Options[1] end,
	Toggle   = function() return false end,
	Textbox  = function() return "" end,
}

local function build(def)
	if Registry.feats[def.Id] then return end
	local sec = sectionFor(def)
	local saved = Registry.config[def.Id] or {}
	local h = { Def = def, state = false, values = {}, sync = {} }
	Registry.feats[def.Id] = h

	local function run(on)
		h.state = on
		local ok, err = pcall(def.Apply, on, h.values, h)
		if not ok then warn(("[Versik] %s: %s"):format(def.Id, tostring(err))) end
		saveSoon()
	end

	if def.Kind == "button" then
		h.Run = function() run(true) end
		sec:AddButton({ Name = def.Name, Desc = def.Desc, Callback = h.Run })
	else
		local tog
		local function set(v, from)
			v = v and true or false
			run(v)
			if from ~= "ui" and tog then tog.Set(v, true) end
			for _, fn in ipairs(h.sync) do fn(v) end
		end
		tog = sec:AddToggle({ Name = def.Name, Desc = def.Desc, Callback = function(v) set(v, "ui") end })
		h.Set = function(v) set(v, "api") end
	end

	for _, s in ipairs(def.Settings or {}) do
		local o = table.clone(s)
		local kind = o.Type or "Slider"
		o.Type = nil
		local key = o.Key or o.Name
		local d = saved.values and saved.values[key]
		if d == nil then d = o.Default end
		if d == nil and SettingDefaults[kind] then d = SettingDefaults[kind](o) end
		o.Default = d
		h.values[key] = d
		local cb = o.Callback
		o.Callback = function(v)
			h.values[key] = v
			if cb then cb(v, h) end
			saveSoon()
		end
		local adder = sec["Add" .. kind]
		if adder then adder(sec, o) else warn("[Versik] unknown setting type: " .. tostring(kind)) end
	end

	Registry.add(h)
	if h.Set and saved.on then h.Set(true) end
end

function Lib:Register(def)
	assert(def and def.Id and def.Name and def.Apply, "Register needs Id, Name, Apply")
	if Registry.byId[def.Id] then return Registry.feats[def.Id] end
	def.Tab = def.Tab or "Main"
	def.Section = def.Section or "Features"
	Registry.byId[def.Id] = def
	table.insert(Registry.list, def)
	if Registry.window then build(def) end
	return def
end

function Lib:Get(id) return Registry.feats[id] end
function Lib:Features() return Registry.list end

function Lib:SetFeature(id, on)
	local h = Registry.feats[id]
	if not h then return false end
	if h.Run then h.Run() elseif h.Set then h.Set(on) end
	return true
end

function Lib:Mount(cfg)
	cfg = cfg or {}
	if cfg.Image == nil or cfg.Image == "" then cfg.Image = LOGO_URL end
	Lib:LoadConfig()
	table.clear(Registry.tabs); table.clear(Registry.sections); table.clear(Registry.feats)
	Registry._discordBuilt = false
	local w = self:CreateWindow(cfg)
	Registry.window = w
	FX.Build(w)
	Hud.Build(w, cfg)
	w.Gui.Destroying:Connect(function()
		for _, h in pairs(Registry.feats) do
			if h.state and h.Def.Kind ~= "button" then pcall(h.Def.Apply, false, h.values, h) end
		end
		pruneRegistry()
	end)
	for _, def in ipairs(Registry.list) do build(def) end
	self:BuildDiscord()
	return w
end

return Lib -- must be the last line of the core file

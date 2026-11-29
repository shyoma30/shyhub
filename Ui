--------------------------------------------------------------------------------
-- Versik Core  ·  v4.2
--------------------------------------------------------------------------------
local LOGO_URL = "https://i.imgur.com/CVA09x9.png"
local DISCORD_CODE = "dteHcrmBk"
local DISCORD_URL = "https://discord.gg/" .. DISCORD_CODE

local CREDITS_DATA = {
	Founder   = { Name = "shyoma30", Role = "Founder & Lead Developer", Badge = "FOUNDER", Color = Color3.fromRGB(234, 179, 8) },
	CoFounder = { Name = "jamal9eats", Role = "Co-Founder & Core Developer", Badge = "CO-FOUNDER", Color = Color3.fromRGB(96, 165, 250) },
	Testers   = {
		{ Name = "itzzzzjosh098", Role = "Quality Assurance", Badge = "QA", Color = Color3.fromRGB(52, 211, 153) },
		{ Name = "chaosburger66yt", Role = "Quality Assurance", Badge = "QA", Color = Color3.fromRGB(52, 211, 153) },
	},
}

local HttpService = game:GetService("HttpService")
local Players = game:GetService("Players")
local TweenService = game:GetService("TweenService")
local UserInputService = game:GetService("UserInputService")
local RunService = game:GetService("RunService")
local Lighting = game:GetService("Lighting")
local StatsService = game:GetService("Stats")
local GuiService = game:GetService("GuiService")

local LocalPlayer = Players.LocalPlayer
local PlayerGui = LocalPlayer:FindFirstChildOfClass("PlayerGui") or LocalPlayer:WaitForChild("PlayerGui")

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

local sin, cos, abs, floor, clamp, max, min, random, sqrt, atan2, deg =
	math.sin, math.cos, math.abs, math.floor, math.clamp, math.max, math.min, math.random, math.sqrt, math.atan2, math.deg
local udim2FromScale, udim2FromOffset, udim2New = UDim2.fromScale, UDim2.fromOffset, UDim2.new

--------------------------------------------------------------------------------
-- typography & motion tokens
--------------------------------------------------------------------------------
local FONT_REG, FONT_MED, FONT_BOLD, FONT_MONO =
	Enum.Font.Gotham, Enum.Font.GothamMedium, Enum.Font.GothamBold, Enum.Font.Code
pcall(function()
	if Enum.Font.BuilderSans then
		FONT_REG = Enum.Font.BuilderSans
		FONT_MED = Enum.Font.BuilderSansMedium
		FONT_BOLD = Enum.Font.BuilderSansBold
	end
	if Enum.Font.RobotoMono then
		FONT_MONO = Enum.Font.RobotoMono
	end
end)

local FAST   = TweenInfo.new(0.12, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)
local SLOW   = TweenInfo.new(0.20, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
local BACK   = TweenInfo.new(0.20, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
local SMOOTH = TweenInfo.new(0.22, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
local SPRING = TweenInfo.new(0.22, Enum.EasingStyle.Quint, Enum.EasingDirection.Out)
local MICRO  = TweenInfo.new(0.08, Enum.EasingStyle.Quad, Enum.EasingDirection.Out)

--------------------------------------------------------------------------------
-- themes & custom theme engine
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
	Versik         = theme(c(13,13,16), c(18,19,24), c(24,25,32), c(31,33,42), c(42,44,56), c(139,92,246), c(242,243,247), c(142,146,160), c(99,102,241)),
	["Versik Gold"]= theme(c(13,13,15), c(19,18,22), c(26,25,30), c(34,32,39), c(48,45,55), c(234,179,8), c(246,244,240), c(154,148,138), c(245,158,11)),
	["Versik Red"] = theme(c(14,11,13), c(20,16,19), c(28,22,26), c(37,29,34), c(54,40,48), c(244,63,94), c(248,241,243), c(162,144,150), c(225,29,72)),
	Eclipse        = theme(c(14,14,17), c(20,20,24), c(27,27,33), c(35,35,43), c(48,48,58), c(249,115,22), c(242,242,245), c(148,148,158), c(234,88,12)),
	Celestial      = theme(c(11,15,26), c(16,22,38), c(23,31,52), c(31,41,68), c(43,57,92), c(59,130,246), c(236,242,255), c(138,152,182), c(99,102,241)),
	Crimson        = theme(c(18,10,12), c(26,15,17), c(36,21,24), c(47,27,31), c(68,38,44), c(225,61,79), c(248,238,240), c(168,138,144), c(244,114,94)),
	Aurora         = theme(c(10,20,18), c(15,29,26), c(21,40,35), c(28,52,46), c(38,70,61), c(16,185,129), c(238,247,243), c(138,170,158), c(20,184,166)),
	Nebula         = theme(c(16,12,24), c(23,17,35), c(32,24,48), c(42,32,62), c(58,44,86), c(168,85,247), c(243,238,252), c(154,140,178), c(217,70,239)),
	Solar          = theme(c(20,16,10), c(28,22,14), c(38,30,19), c(49,39,25), c(68,54,34), c(245,158,11), c(250,245,235), c(172,158,132), c(234,88,12)),
	Starlight      = theme(c(15,17,23), c(21,24,33), c(29,33,45), c(38,43,58), c(52,58,78), c(165,180,252), c(244,246,255), c(146,152,174), c(129,140,248)),
	Cyberpunk      = theme(c(12,9,20), c(18,13,30), c(26,19,42), c(35,26,56), c(56,40,88), c(236,72,153), c(248,238,248), c(164,142,174), c(6,182,212)),
	Abyss          = theme(c(8,12,16), c(12,18,24), c(17,26,34), c(23,35,46), c(32,48,62), c(34,211,238), c(232,242,247), c(128,150,162), c(59,130,246)),
	Midnight       = theme(c(10,10,14), c(15,15,21), c(22,22,30), c(29,29,39), c(42,42,56), c(124,108,255), c(240,240,248), c(144,144,166), c(96,165,250)),
	Sakura         = theme(c(22,15,19), c(31,21,27), c(42,29,37), c(54,37,47), c(74,50,64), c(244,114,182), c(252,242,247), c(178,148,164), c(251,146,160)),
	Ocean          = theme(c(8,16,24), c(12,24,36), c(17,34,50), c(23,44,64), c(32,60,86), c(56,189,248), c(234,246,255), c(132,162,182), c(59,130,246)),
	Matcha         = theme(c(14,18,14), c(20,26,20), c(28,36,27), c(36,46,35), c(50,64,48), c(132,204,22), c(240,246,236), c(150,166,142), c(163,230,53)),
	Dracula        = theme(c(22,23,30), c(30,31,40), c(40,42,54), c(50,52,67), c(68,70,90), c(189,147,249), c(248,248,242), c(156,162,186), c(255,121,198)),
	Sunset         = theme(c(21,12,16), c(30,17,23), c(41,23,31), c(53,30,40), c(74,42,54), c(251,113,133), c(252,241,238), c(178,146,148), c(249,115,22)),
	Vaporwave      = theme(c(16,10,26), c(24,15,38), c(33,21,52), c(43,28,68), c(62,40,96), c(34,211,238), c(245,240,255), c(164,148,192), c(232,121,249)),
	BloodMoon      = theme(c(13,8,8), c(20,12,12), c(28,16,16), c(38,22,22), c(56,30,30), c(239,68,68), c(248,236,236), c(168,134,134), c(249,115,22)),
	Mono           = theme(c(12,12,13), c(18,18,20), c(26,26,29), c(34,34,38), c(48,48,54), c(228,228,231), c(244,244,246), c(148,148,156), c(161,161,170)),
	Snow           = theme(c(241,243,247), c(248,249,252), c(255,255,255), c(235,238,245), c(214,219,229), c(79,70,229), c(24,27,38), c(107,114,132), c(99,102,241)),
	Nord           = theme(c(36,41,51), c(46,52,64), c(56,63,78), c(65,73,90), c(76,86,106), c(136,192,208), c(236,239,244), c(165,176,194), c(129,161,193)),
	Catppuccin     = theme(c(24,24,37), c(30,30,46), c(45,46,64), c(60,62,82), c(79,82,104), c(203,166,247), c(205,214,244), c(166,173,200), c(245,194,231)),
	Gruvbox        = theme(c(29,32,33), c(40,40,40), c(54,50,48), c(68,63,60), c(90,82,76), c(254,128,25), c(235,219,178), c(168,153,132), c(250,189,47)),
	TokyoNight     = theme(c(22,22,30), c(26,27,38), c(34,37,54), c(43,48,69), c(58,64,92), c(122,162,247), c(192,202,245), c(130,140,184), c(187,154,247)),
	Synthwave      = theme(c(18,11,32), c(27,16,46), c(37,22,62), c(48,29,80), c(70,42,114), c(244,114,182), c(252,242,255), c(182,150,206), c(34,211,238)),
	Emerald        = theme(c(9,18,14), c(14,26,21), c(20,36,29), c(27,48,38), c(38,68,54), c(52,211,153), c(236,249,243), c(138,174,156), c(16,185,129)),
	Amethyst       = theme(c(15,12,22), c(22,17,32), c(31,24,45), c(40,31,58), c(58,44,84), c(167,139,250), c(243,238,255), c(156,144,182), c(192,132,252)),
	RoseGold       = theme(c(20,16,17), c(29,23,25), c(39,31,34), c(50,40,44), c(70,55,60), c(244,162,158), c(250,242,242), c(178,154,154), c(251,191,172)),
	Obsidian       = theme(c(9,9,11), c(14,14,18), c(20,20,26), c(27,27,35), c(39,39,50), c(129,140,248), c(240,241,248), c(138,142,158), c(99,102,241)),
	Onyx           = theme(c(7,7,9), c(12,12,15), c(18,18,23), c(25,25,32), c(37,37,47), c(244,244,246), c(242,242,247), c(136,138,150), c(161,161,170)),
	Phantom        = theme(c(11,13,18), c(16,20,27), c(22,28,38), c(29,37,50), c(42,54,72), c(45,212,191), c(236,246,250), c(138,160,174), c(56,189,248)),
	Hyperion       = theme(c(14,11,20), c(21,16,30), c(29,22,42), c(38,29,55), c(56,42,82), c(251,146,60), c(248,242,255), c(168,152,190), c(168,85,247)),
	Velvet         = theme(c(18,10,15), c(26,15,22), c(36,21,31), c(47,28,40), c(68,40,58), c(236,72,153), c(250,239,245), c(176,144,162), c(244,114,182)),
	Cobalt         = theme(c(9,14,26), c(14,21,38), c(20,30,54), c(27,40,70), c(39,58,100), c(59,130,246), c(236,243,255), c(138,158,194), c(37,99,235)),
	Mocha          = theme(c(18,15,14), c(26,22,20), c(35,30,27), c(45,39,35), c(64,54,48), c(214,166,126), c(246,240,235), c(170,154,144), c(232,190,150)),
	Glacier        = theme(c(11,18,24), c(16,26,35), c(22,36,48), c(29,47,62), c(42,68,90), c(125,211,252), c(240,249,255), c(144,176,194), c(56,189,248)),
	Volcanic       = theme(c(16,10,9), c(24,14,13), c(33,20,18), c(43,26,23), c(64,38,33), c(249,115,22), c(250,239,235), c(176,144,136), c(239,68,68)),
	["Cyber Lime"] = theme(c(10,14,11), c(15,21,16), c(21,30,23), c(28,40,30), c(40,58,44), c(163,230,53), c(240,250,238), c(146,174,144), c(52,211,153)),
	Royal          = theme(c(13,12,24), c(19,17,36), c(27,24,50), c(36,32,65), c(54,48,96), c(234,179,8), c(246,244,255), c(158,154,190), c(139,92,246)),
	Lavender       = theme(c(18,17,26), c(26,24,37), c(35,33,50), c(45,42,64), c(64,60,90), c(196,181,253), c(246,243,255), c(164,158,192), c(244,114,182)),
	Jade           = theme(c(9,19,17), c(14,28,25), c(20,39,35), c(27,51,46), c(38,72,64), c(45,212,191), c(236,250,246), c(138,178,168), c(52,211,153)),
	Christmas      = theme(c(11,18,14), c(16,26,20), c(22,36,28), c(29,47,36), c(42,66,52), c(220,38,38), c(242,248,244), c(144,172,154), c(22,163,74)),
	Yuletide       = theme(c(18,12,13), c(26,18,19), c(36,25,27), c(47,33,35), c(68,46,50), c(234,179,8), c(248,242,238), c(174,150,148), c(220,38,38)),
	Frostbite      = theme(c(10,16,24), c(15,23,35), c(21,33,49), c(28,44,64), c(42,64,92), c(125,211,252), c(238,246,255), c(138,164,192), c(186,230,253)),
	["Candy Cane"] = theme(c(20,12,15), c(29,18,22), c(40,25,31), c(52,33,40), c(74,46,56), c(244,63,94), c(252,246,248), c(182,152,162), c(251,113,133)),
	Gingerbread    = theme(c(20,15,11), c(29,22,16), c(40,30,22), c(52,39,29), c(74,55,40), c(217,119,6), c(250,242,234), c(176,154,134), c(220,38,38)),
	Polar          = theme(c(12,19,26), c(17,28,38), c(24,39,52), c(32,51,68), c(46,72,96), c(125,211,252), c(240,250,255), c(146,178,198), c(56,189,248)),
	Krampus        = theme(c(15,9,11), c(22,13,16), c(31,18,22), c(41,24,30), c(62,34,42), c(225,29,72), c(246,234,238), c(166,134,142), c(148,163,184)),
	Mistletoe      = theme(c(10,20,15), c(15,30,22), c(21,42,31), c(28,54,40), c(40,76,57), c(74,222,128), c(238,250,242), c(144,180,158), c(239,68,68)),
	Wintergreen    = theme(c(9,20,17), c(14,30,25), c(20,42,35), c(27,55,46), c(38,76,64), c(52,211,153), c(236,252,247), c(140,182,170), c(110,231,183)),
	Sugarplum      = theme(c(17,12,24), c(25,18,35), c(35,25,49), c(46,33,64), c(66,47,90), c(192,132,252), c(248,240,255), c(170,148,192), c(244,114,182)),
	Hearthfire     = theme(c(20,13,10), c(29,19,14), c(40,26,19), c(52,34,25), c(74,48,35), c(249,115,22), c(252,242,235), c(182,150,134), c(250,204,21)),
	Evergreen      = theme(c(10,17,12), c(15,25,18), c(21,35,25), c(28,46,33), c(40,66,47), c(34,197,94), c(236,248,238), c(142,174,150), c(234,179,8)),
	Silverbell     = theme(c(15,18,23), c(22,26,33), c(30,36,46), c(39,47,60), c(56,67,84), c(203,213,225), c(244,247,252), c(148,160,178), c(147,197,253)),
	Nutcracker     = theme(c(20,11,14), c(29,16,20), c(40,22,28), c(52,29,37), c(74,41,52), c(234,179,8), c(252,244,238), c(180,150,154), c(225,29,72)),
}

local BuiltInThemes = {}
for k in pairs(Themes) do BuiltInThemes[k] = true end

local ThemeNames = {
	"Versik", "Versik Gold", "Versik Red",
	"Eclipse", "Celestial", "Crimson", "Aurora", "Nebula", "Solar", "Starlight", "Cyberpunk", "Abyss",
	"Midnight", "Sakura", "Ocean", "Matcha", "Dracula", "Sunset", "Vaporwave", "BloodMoon", "Mono", "Snow",
	"Nord", "Catppuccin", "Gruvbox", "TokyoNight", "Synthwave", "Emerald", "Amethyst", "RoseGold", "Obsidian",
	"Onyx", "Phantom", "Hyperion", "Velvet", "Cobalt", "Mocha", "Glacier", "Volcanic", "Cyber Lime", "Royal",
	"Lavender", "Jade", "Christmas", "Yuletide", "Frostbite", "Candy Cane", "Gingerbread", "Polar", "Krampus",
	"Mistletoe", "Wintergreen", "Sugarplum", "Hearthfire", "Evergreen", "Silverbell", "Nutcracker",
}
local StyleNames = {}
local CustomThemes = {}
local galleryHooks = {}

local function serializeTheme(th)
	local out = {}
	for i = 1, #THEME_ROLES do
		local role = THEME_ROLES[i]
		local col = th[role]
		if typeof(col) == "Color3" then out[role] = col:ToHex() end
	end
	return out
end

local function deserializeTheme(tbl)
	if type(tbl) ~= "table" then return nil end
	local out = {}
	local fallback = Themes.Versik
	for i = 1, #THEME_ROLES do
		local role = THEME_ROLES[i]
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
		local ok = pcall(galleryHooks[i])
		if not ok then table.remove(galleryHooks, i) end
	end
end

--------------------------------------------------------------------------------
-- core state & restrained defaults
--------------------------------------------------------------------------------
local Lib = {
	Themes = Themes,
	ThemeNames = ThemeNames,
	CustomThemes = CustomThemes,
	StyleNames = StyleNames,
	IsMobile = IsMobile,
	Logo = LOGO_URL,
	Version = "4.2",
}
local State = { Theme = "Versik", Accent = nil, BaseAccent = nil, Rounding = 1, Opacity = 0.98, Scale = 1, Listening = false }

Lib.UI = {
	fx = {
		on = false, menuOnly = true, style = "Versik Sovereign", tint = "Theme",
		opacity = 0.65, density = IsMobile and 0.55 or 0.85, speed = 1, deco = false, lightning = false,
		vignette = false, vignetteStrength = 0.35, fade = 0.8, trail = false, burst = false,
		interactive = not IsMobile, bokeh = false,
	},
	stats = {
		on = true, logo = true, name = not IsMobile, ping = true, fps = true, players = not IsMobile, time = false,
		quality = true, scale = IsMobile and 0.9 or 1, opacity = 0.96, preset = "Top Right",
	},
	keys = {
		on = not IsMobile, showUnbound = false, maxRows = 7, scale = 1, opacity = 0.96,
		collapsed = false, menu = "",
	},
	look = {
		theme = "", accent = "", customAccent = false, rainbow = false, rainbowSpeed = 1,
		border = false, glow = false, blur = false, ripple = false, shimmer = false,
		opacity = 0.98, rounding = 1, scale = 1,
		vBg = false, vBgStyle = "Minimal Corner", vBgOpacity = 0.18, vBgAnim = false,
		moveFade = true, moveFadeAmount = 0.32, moveFadeSpeed = 10,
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

local CONFIG_FILE = "Versik_config.json"
local CONFIG_GROUPS = { "fx", "stats", "keys", "look" }
local HAS_FS = typeof(writefile) == "function" and typeof(readfile) == "function" and typeof(isfile) == "function"
local function canFile() return HAS_FS end

function Lib:SaveConfig()
	if not HAS_FS then return end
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
	if not HAS_FS then return end
	pcall(function()
		local path = isfile(CONFIG_FILE) and CONFIG_FILE or (isfile("SHub_config.json") and "SHub_config.json" or nil)
		if not path then return end
		local rawContent = readfile(path)
		if type(rawContent) ~= "string" or #rawContent < 2 then return end
		local data = HttpService:JSONDecode(rawContent)
		if type(data) ~= "table" then return end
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
		for i = 1, #CONFIG_GROUPS do
			local group = CONFIG_GROUPS[i]
			local src = data[group]
			if type(src) == "table" then
				local dst = UI[group]
				for k, v in pairs(src) do
					local cur = dst[k]
					if cur ~= nil and typeof(v) == typeof(cur) then dst[k] = v end
				end
			end
		end
		if IsMobile then UI.keys.on = false end
		Lib.SavedBinds = type(data.binds) == "table" and data.binds or {}
		Registry.config = type(data.features) == "table" and data.features or {}
	end)
end

local saving = false
local function saveSoon()
	if not Lib.AutoSave or saving then return end
	saving = true
	task.delay(0.8, function()
		saving = false
		Lib:SaveConfig()
	end)
end

--------------------------------------------------------------------------------
-- fast data-oriented binding & UI primitives
--------------------------------------------------------------------------------
local bInst, bProp, bRole = {}, {}, {}
local refreshers, corners, glassList, conns, spinners = {}, {}, {}, {}, {}
local orders = setmetatable({}, { __mode = "k" })
local cardStroke = setmetatable({}, { __mode = "k" })

local function kp(t, v) return NumberSequenceKeypoint.new(t, v) end
local function ckp(t, v) return ColorSequenceKeypoint.new(t, v) end

local function shiftHue(col, d)
	local h, s, v = col:ToHSV()
	return Color3.fromHSV((h + d) % 1, s, v)
end

local function C(role)
	local t = Themes[State.Theme] or Themes.Versik
	if role == "Accent" then
		return State.Accent or t.Accent or Themes.Versik.Accent
	elseif role == "Accent2" then
		if State.Accent then return shiftHue(State.Accent, 0.05) end
		return t.Accent2 or shiftHue(t.Accent or Themes.Versik.Accent, 0.05)
	end
	return t[role] or Themes.Versik[role] or WHITE
end

local function onAccent()
	local a = C("Accent")
	local lum = 0.299 * a.R + 0.587 * a.G + 0.114 * a.B
	return lum > 0.64 and c(14, 14, 18) or WHITE
end

local function tween(obj, props, info)
	if info == false then
		for k, v in pairs(props) do obj[k] = v end
		return
	end
	TweenService:Create(obj, info or FAST, props):Play()
end

local function make(class, props, children)
	local inst = Instance.new(class)
	local parent
	if props then
		for k, v in pairs(props) do
			if k == "Parent" then parent = v else inst[k] = v end
		end
	end
	if children then
		for i = 1, #children do children[i].Parent = inst end
	end
	if parent then inst.Parent = parent end
	return inst
end

local function connect(signal, fn)
	local con = signal:Connect(fn)
	conns[#conns + 1] = con
	return con
end

local function bind(inst, prop, role)
	inst[prop] = C(role)
	local n = #bInst + 1
	bInst[n] = inst
	bProp[n] = prop
	bRole[n] = role
end

local function reg(fn)
	refreshers[#refreshers + 1] = fn
	fn(false)
end

local function refreshAll(info)
	local roleCache = {}
	for i = 1, #THEME_ROLES do
		local r = THEME_ROLES[i]
		roleCache[r] = C(r)
	end
	local instant = (info == false)
	local tInfo = info or FAST
	for i = #bInst, 1, -1 do
		local inst = bInst[i]
		if inst.Parent then
			local col = roleCache[bRole[i]] or C(bRole[i])
			if instant then
				inst[bProp[i]] = col
			else
				TweenService:Create(inst, tInfo, { [bProp[i]] = col }):Play()
			end
		else
			local last = #bInst
			bInst[i], bProp[i], bRole[i] = bInst[last], bProp[last], bRole[last]
			bInst[last], bProp[last], bRole[last] = nil, nil, nil
		end
	end
	for i = #refreshers, 1, -1 do
		local ok = pcall(refreshers[i], info)
		if not ok then table.remove(refreshers, i) end
	end
end

local function round(inst, r)
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(0, floor(r * State.Rounding + 0.5))
	corner.Parent = inst
	corners[#corners + 1] = { c = corner, r = r }
	return corner
end

local function pill(inst)
	local corner = Instance.new("UICorner")
	corner.CornerRadius = UDim.new(1, 0)
	corner.Parent = inst
	return corner
end

local function outline(inst, role, thickness, trans)
	local s = Instance.new("UIStroke")
	s.Thickness = thickness or 1
	s.ApplyStrokeMode = Enum.ApplyStrokeMode.Border
	if trans then s.Transparency = trans end
	s.Parent = inst
	bind(s, "Color", role or "Stroke")
	return s
end

local function accentGradient(parent, rot)
	local g = make("UIGradient", { Rotation = rot or 0, Parent = parent })
	reg(function()
		if g.Parent then
			local a1 = C("Accent")
			local a2 = a1:Lerp(C("Accent2"), 0.45)
			g.Color = ColorSequence.new(a1, a2)
		end
	end)
	return g
end

local function spinStroke(inst, thick, baseTrans)
	local s = make("UIStroke", { Thickness = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = inst })
	local g = make("UIGradient", { Transparency = NumberSequence.new({ kp(0, 0), kp(0.5, 0.45), kp(1, 0) }), Parent = s })
	spinners[#spinners + 1] = { s = s, g = g, ofs = random(0, 360) }
	local idleTrans = baseTrans or 0.25
	reg(function()
		if not s.Parent then return end
		local on = UI.look.border
		g.Enabled = on
		if on then
			g.Color = ColorSequence.new({ ckp(0, C("Accent")), ckp(0.5, C("Accent2")), ckp(1, C("Accent")) })
			s.Color = WHITE
			s.Thickness = thick or 1.2
			s.Transparency = 0.15
		else
			s.Color = C("Stroke")
			s.Thickness = 1
			s.Transparency = idleTrans
		end
	end)
	return s, g
end

local function label(parent, txt, o)
	o = o or {}
	local l = Instance.new("TextLabel")
	l.BackgroundTransparency = 1
	l.Text = txt
	l.Font = o.Font or FONT_MED
	l.TextSize = o.Size or 12
	l.TextXAlignment = o.AlignX or Enum.TextXAlignment.Left
	l.TextYAlignment = Enum.TextYAlignment.Center
	l.TextWrapped = o.Wrap or false
	l.Size = o.Box or udim2New(1, 0, 1, 0)
	l.Position = o.Pos or udim2New()
	if o.Auto then l.AutomaticSize = o.Auto end
	if o.Z then l.ZIndex = o.Z end
	if o.Truncate then l.TextTruncate = Enum.TextTruncate.AtEnd end
	l.Parent = parent
	if o.Role ~= false then bind(l, "TextColor3", o.Role or "Text") end
	return l
end

local function nextOrder(p)
	local n = (orders[p] or 0) + 1
	orders[p] = n
	return n
end

local function registerGlass(f, mult)
	local entry = { f = f, mult = mult or 1 }
	f.BackgroundTransparency = clamp(1 - State.Opacity * entry.mult, 0, 0.94)
	glassList[#glassList + 1] = entry
end

local function card(parent, h)
	local f = Instance.new("Frame")
	f.Size = udim2New(1, 0, 0, h)
	f.BorderSizePixel = 0
	f.ClipsDescendants = true
	f.LayoutOrder = nextOrder(parent)
	f.Parent = parent
	bind(f, "BackgroundColor3", "Element")
	registerGlass(f, 0.96)
	round(f, 6)
	local s = outline(f, "Stroke", 1, 0.55)
	cardStroke[f] = s
	return f
end

local function makeChevron(parent, pos, z)
	local holder = make("Frame", {
		Size = udim2FromOffset(14, 14),
		AnchorPoint = Vector2.new(0.5, 0.5),
		Position = pos,
		BackgroundTransparency = 1,
		ZIndex = z or 2,
		Parent = parent,
	})
	local leftArm = make("Frame", {
		Size = udim2FromOffset(5, 1.5),
		AnchorPoint = Vector2.new(1, 0.5),
		Position = udim2New(0.5, 0.5, 0.5, 0),
		Rotation = 42,
		BorderSizePixel = 0,
		ZIndex = z or 2,
		Parent = holder,
	})
	local rightArm = make("Frame", {
		Size = udim2FromOffset(5, 1.5),
		AnchorPoint = Vector2.new(0, 0.5),
		Position = udim2New(0.5, -0.5, 0.5, 0),
		Rotation = -42,
		BorderSizePixel = 0,
		ZIndex = z or 2,
		Parent = holder,
	})
	pill(leftArm)
	pill(rightArm)
	bind(leftArm, "BackgroundColor3", "SubText")
	bind(rightArm, "BackgroundColor3", "SubText")
	return holder, leftArm, rightArm
end

local function hover(hit, f)
	local s = cardStroke[f]
	local sheen
	hit.MouseEnter:Connect(function()
		tween(f, { BackgroundColor3 = C("Hover") }, FAST)
		if s then tween(s, { Transparency = 0.25 }, FAST) end
		if UI.look.shimmer and f.ClipsDescendants then
			if sheen and sheen.Parent then sheen:Destroy() end
			sheen = make("Frame", {
				Size = udim2New(0.28, 0, 2, 0), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(-0.18, 0.5),
				Rotation = 20, BackgroundColor3 = WHITE, BackgroundTransparency = 0.93, BorderSizePixel = 0, ZIndex = 0, Parent = f,
			})
			make("UIGradient", { Transparency = NumberSequence.new({ kp(0, 1), kp(0.5, 0), kp(1, 1) }), Parent = sheen })
			tween(sheen, { Position = udim2FromScale(1.18, 0.5), BackgroundTransparency = 1 }, TweenInfo.new(0.36, Enum.EasingStyle.Quad, Enum.EasingDirection.Out))
			local ref = sheen
			task.delay(0.38, function() if ref and ref.Parent then ref:Destroy() end end)
		end
	end)
	hit.MouseLeave:Connect(function()
		tween(f, { BackgroundColor3 = C("Element") }, FAST)
		if s then tween(s, { Color = C("Stroke"), Transparency = 0.55 }, FAST) end
	end)
end

local function isPress(i)
	return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch
end

local function ripple(f)
	if not UI.look.ripple or not f or not f.Parent then return end
	local absPos, size = f.AbsolutePosition, f.AbsoluteSize
	if size.X < 1 or size.Y < 1 then return end
	local m = UserInputService:GetMouseLocation()
	local rx = clamp((m.X - absPos.X) / size.X, 0, 1)
	local ry = clamp((m.Y - absPos.Y) / size.Y, 0, 1)
	local d = max(size.X, size.Y) * 2
	local r = make("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(rx, ry), Size = udim2FromScale(0, 0),
		BackgroundColor3 = WHITE, BackgroundTransparency = 0.88, BorderSizePixel = 0, ZIndex = 0, Parent = f,
	})
	pill(r)
	tween(r, { Size = udim2FromScale(d / size.X, d / size.Y), BackgroundTransparency = 1 }, TweenInfo.new(0.36, Enum.EasingStyle.Quart, Enum.EasingDirection.Out))
	task.delay(0.38, function() if r.Parent then r:Destroy() end end)
end

local function makeDraggable(handle, target)
	local dragging, moved, active, startPos, startUDim = false, false, nil, nil, nil
	handle.InputBegan:Connect(function(i)
		if isPress(i) then
			dragging, moved, active = true, false, i
			startPos, startUDim = i.Position, target.Position
		end
	end)
	connect(UserInputService.InputChanged, function(i)
		if not dragging then return end
		if i == active or i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch then
			local d = i.Position - startPos
			if not moved and d.Magnitude > 4 then moved = true end
			if moved then
				target.Position = udim2New(startUDim.X.Scale, startUDim.X.Offset + d.X, startUDim.Y.Scale, startUDim.Y.Offset + d.Y)
			end
		end
	end)
	connect(UserInputService.InputEnded, function(i)
		if dragging and (i == active or (isPress(i) and active and active.UserInputType == i.UserInputType)) then
			dragging = false
		end
	end)
	return { moved = function() return moved end, isDragging = function() return dragging end }
end

local function fit(w, h)
	local cam = workspace.CurrentCamera
	if not cam then return 1 end
	local vp = cam.ViewportSize
	local pad = IsMobile and 14 or 28
	return clamp(min((vp.X - pad) / w, (vp.Y - pad) / h), 0.38, 1)
end

--------------------------------------------------------------------------------
-- disk-cached non-blocking logo loader
--------------------------------------------------------------------------------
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

	local getAsset = getcustomasset or getsynasset
	if image == LOGO_URL and HAS_FS and getAsset then
		for _, cachedFile in ipairs({ "Versik_logo.png", "Versik_logo.jpg" }) do
			if isfile(cachedFile) then
				local ok, asset = pcall(getAsset, cachedFile)
				if ok and asset then
					cachedLogoAsset = asset
					return task.spawn(cb, asset)
				end
			end
		end
	end

	logoCallbacks[#logoCallbacks + 1] = cb
	if logoFetching then return end
	logoFetching = true

	task.spawn(function()
		local req = (syn and syn.request) or http_request or request
		local assetUrl = nil
		if req and HAS_FS and getAsset then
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
		cachedLogoAsset = assetUrl
		logoFetching = false
		if assetUrl then
			for i = 1, #logoCallbacks do task.spawn(logoCallbacks[i], assetUrl) end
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
		round(img, radius or 5)
		local function reveal()
			if not img.Parent or not parent.Parent then return end
			parent.BackgroundTransparency = 1
			local ring = parent:FindFirstChildOfClass("UIStroke")
			if ring then ring.Enabled = false end
			local grad = parent:FindFirstChildOfClass("UIGradient")
			if grad then grad.Enabled = false end
			if textObj then textObj.TextTransparency = 1 end
		end
		if img.IsLoaded then
			reveal()
		else
			local con
			con = img:GetPropertyChangedSignal("IsLoaded"):Connect(function()
				if img.IsLoaded then
					if con then con:Disconnect() end
					reveal()
				end
			end)
			task.delay(3, function()
				if con and con.Connected then con:Disconnect() end
				if img.Parent and not img.IsLoaded then img:Destroy() end
			end)
		end
	end)
end

local function logoTile(parent, size, radius, letter, image, pos, textSize)
	local logo = make("Frame", { Size = udim2FromOffset(size, size), Position = pos or udim2New(), BorderSizePixel = 0, Parent = parent })
	bind(logo, "BackgroundColor3", "Accent")
	round(logo, min(radius, 6))
	local t = label(logo, letter, { Font = FONT_BOLD, Size = textSize or floor(size * 0.52), AlignX = Enum.TextXAlignment.Center, Role = false })
	reg(function(tt) tween(t, { TextColor3 = onAccent() }, tt) end)
	logoImage(logo, image, t, radius)
	return logo, t
end

--------------------------------------------------------------------------------
-- procedural minimal sidebar icons (zero emoji dependency)
--------------------------------------------------------------------------------
local BuiltInIcons = {}

function BuiltInIcons.sliders(parent)
	local box = make("Frame", { Size = udim2FromOffset(14, 14), Position = udim2New(0, 10, 0.5, -7), BackgroundTransparency = 1, ZIndex = 2, Parent = parent })
	local parts = {}
	for i, xDot in ipairs({ 0.28, 0.72, 0.42 }) do
		local y = (i - 1) * 4 + 3
		local line = make("Frame", { Size = udim2New(1, -2, 0, 1.3), Position = udim2FromOffset(1, y), BorderSizePixel = 0, ZIndex = 2, Parent = box })
		local knob = make("Frame", { Size = udim2FromOffset(3.5, 3.5), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2New(xDot, 0, 0, y + 0.6), BorderSizePixel = 0, ZIndex = 3, Parent = box })
		pill(line)
		pill(knob)
		parts[#parts + 1] = line
		parts[#parts + 1] = knob
	end
	return box, parts
end

function BuiltInIcons.credits(parent)
	local box = make("Frame", { Size = udim2FromOffset(14, 14), Position = udim2New(0, 10, 0.5, -7), BackgroundTransparency = 1, ZIndex = 2, Parent = parent })
	local head = make("Frame", { Size = udim2FromOffset(5, 5), AnchorPoint = Vector2.new(0.5, 0), Position = udim2New(0.5, 0, 0, 1), BorderSizePixel = 0, ZIndex = 2, Parent = box })
	local shld = make("Frame", { Size = udim2FromOffset(10, 5), AnchorPoint = Vector2.new(0.5, 1), Position = udim2New(0.5, 0, 1, -1), BorderSizePixel = 0, ZIndex = 2, Parent = box })
	pill(head)
	make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = shld })
	return box, { head, shld }
end

--------------------------------------------------------------------------------
-- Versik Subtle Architectural Watermark (optional inside Window Body)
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
		Visible = false,
		ZIndex = 0,
		Parent = body,
	})

	local state = { parts = {}, grads = {}, items = {}, bx = 0.86, by = 0.78, vx = 0.06, vy = 0.045 }

	local function clearParts()
		layer:ClearAllChildren()
		table.clear(state.parts)
		table.clear(state.grads)
		table.clear(state.items)
	end

	local function makeVNode(xScale, yScale, sz, baseT, swapGrad)
		local holderF = make("Frame", {
			Size = udim2FromOffset(sz, sz),
			AnchorPoint = Vector2.new(0.5, 0.5),
			Position = udim2FromScale(xScale, yScale),
			BackgroundTransparency = 1,
			ZIndex = 0,
			Parent = layer,
		})
		local mainV = make("TextLabel", {
			Size = udim2FromScale(1, 1),
			BackgroundTransparency = 1,
			Text = "V",
			Font = FONT_BOLD,
			TextSize = floor(sz * 0.8),
			TextColor3 = WHITE,
			ZIndex = 0,
			Parent = holderF,
		})
		local mg = make("UIGradient", { Rotation = 45, Parent = mainV })
		state.grads[#state.grads + 1] = { g = mg, swap = swapGrad }
		state.parts[#state.parts + 1] = { inst = mainV, base = baseT, prop = "TextTransparency" }
		local item = { f = holderF, mainV = mainV, grad = mg, x0 = xScale, y0 = yScale }
		state.items[#state.items + 1] = item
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
			makeVNode(0.86, 0.78, floor(120 * u), 0.76, false)
		elseif style == "Corner Bounce" then
			state.bx, state.by = 0.84, 0.76
			makeVNode(state.bx, state.by, floor(110 * u), 0.74, false)
		elseif style == "Dual Corners" then
			makeVNode(0.87, 0.79, floor(115 * u), 0.78, false)
			makeVNode(0.14, 0.21, floor(90 * u), 0.84, true)
		else
			makeVNode(0.89, 0.82, floor(104 * u), 0.82, false)
		end

		state.paint()
		state.applyOpacity(0)
	end

	function state.paint()
		local a1, a2 = C("Accent"), C("Accent2")
		for i = 1, #state.grads do
			local item = state.grads[i]
			if item.g and item.g.Parent then
				item.g.Color = item.swap and ColorSequence.new(a2, a1) or ColorSequence.new(a1, a2)
			end
		end
	end

	function state.applyOpacity(pulse)
		local mult = clamp(UI.look.vBgOpacity + (pulse or 0), 0, 1)
		for i = 1, #state.parts do
			local p = state.parts[i]
			if p.inst and p.inst.Parent then
				p.inst[p.prop] = clamp(1 - (1 - p.base) * mult, 0, 1)
			end
		end
	end

	function state.step(dt, clock)
		if not UI.look.vBg or not layer.Visible then return end
		if not UI.look.vBgAnim then return end
		local style = UI.look.vBgStyle
		state.applyOpacity(sin(clock * 1.4) * 0.03)
		for idx = 1, #state.items do
			local it = state.items[idx]
			if it.f and it.f.Parent then
				local ph = (idx - 1) * 2
				it.grad.Rotation = (clock * 24 + idx * 60) % 360
				if style == "Corner Bounce" and idx == 1 then
					state.bx += state.vx * dt
					state.by += state.vy * dt
					if state.bx > 0.90 then state.bx = 0.90; state.vx = -abs(state.vx)
					elseif state.bx < 0.10 then state.bx = 0.10; state.vx = abs(state.vx) end
					if state.by > 0.84 then state.by = 0.84; state.vy = -abs(state.vy)
					elseif state.by < 0.16 then state.by = 0.16; state.vy = abs(state.vy) end
					it.f.Position = udim2FromScale(state.bx, state.by)
				else
					it.f.Position = udim2FromScale(it.x0 + sin(clock * 0.8 + ph) * 0.02, it.y0 + cos(clock * 1.0 + ph) * 0.025)
				end
			end
		end
	end

	reg(function() if UI.look.vBg then state.paint() end end)
	state.rebuild()
	return state
end

--------------------------------------------------------------------------------
-- section elements (clean layout + lazy heavy sub-panels)
--------------------------------------------------------------------------------
local Section = {}
Section.__index = Section

local ROW_H = IsMobile and 34 or 32
local ROW_DESC_H = IsMobile and 46 or 44

local function indexItem(sec, f, name)
	if sec and sec.Tab then
		local items = sec.Tab.items
		items[#items + 1] = { f = f, name = string.lower(tostring(name or "")), sec = sec }
	end
end

function Section:AddLabel(text)
	local l = label(self.Frame, text, { Font = FONT_REG, Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y })
	l.LayoutOrder = nextOrder(self.Frame)
	indexItem(self, l, text)
	return l
end

function Section:AddCard(o)
	o = o or {}
	local f = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BorderSizePixel = 0, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	bind(f, "BackgroundColor3", "Element")
	registerGlass(f, 0.96)
	round(f, 6)
	outline(f, "Stroke", 1, 0.55)
	local bar = make("Frame", { Size = udim2New(0, 2, 1, -16), Position = udim2FromOffset(8, 8), BorderSizePixel = 0, Parent = f })
	pill(bar)
	if o.Color then bar.BackgroundColor3 = o.Color else bind(bar, "BackgroundColor3", "Accent") end
	local inner = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = f })
	make("UIPadding", { PaddingTop = UDim.new(0, 8), PaddingBottom = UDim.new(0, 9), PaddingLeft = UDim.new(0, 17), PaddingRight = UDim.new(0, 10), Parent = inner })
	make("UIListLayout", { Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder, Parent = inner })
	local title = label(inner, o.Title or "", { Font = FONT_BOLD, Size = 12, Box = udim2New(1, 0, 0, 16) })
	title.LayoutOrder = 1
	local body = label(inner, o.Body or o.Content or "", { Font = FONT_REG, Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y })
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
	local dot = make("Frame", { Size = udim2FromOffset(6, 6), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 12, 0, 16), BorderSizePixel = 0, Parent = f })
	pill(dot)
	if col then dot.BackgroundColor3 = col else bind(dot, "BackgroundColor3", "Accent") end
	label(f, "@" .. username, { Font = FONT_BOLD, Size = 12, Box = udim2New(1, -104, 0, 16), Pos = udim2FromOffset(24, 8), Truncate = true })
	label(f, roleText, { Font = FONT_REG, Size = 11, Role = "SubText", Box = udim2New(1, -28, 0, 14), Pos = udim2FromOffset(24, 24), Truncate = true })
	local badge = make("Frame", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 18), AnchorPoint = Vector2.new(1, 0), Position = udim2New(1, -10, 0, 8), BorderSizePixel = 0, BackgroundTransparency = 0.88, Parent = f })
	if col then badge.BackgroundColor3 = col else bind(badge, "BackgroundColor3", "Accent") end
	round(badge, 4)
	make("UIPadding", { PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6), Parent = badge })
	local bl = label(badge, badgeText, { Font = FONT_MONO, Size = 9, AlignX = Enum.TextXAlignment.Center, Box = udim2FromOffset(0, 18), Auto = Enum.AutomaticSize.X, Role = col and false or "Accent" })
	if col then bl.TextColor3 = col end
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.MouseButton1Click:Connect(function()
		ripple(f)
		local copy = setclipboard or toclipboard or (Clipboard and Clipboard.set)
		if typeof(copy) == "function" then
			pcall(copy, username)
			if Registry.window then Registry.window:Notify("Copied", "Copied @" .. username .. " to clipboard", 2.2, "Success") end
		end
	end)
	indexItem(self, f, username .. " " .. roleText .. " " .. badgeText)
	return f
end

function Section:AddDivider(text)
	local f = make("Frame", { Size = udim2New(1, 0, 0, text and 20 or 8), BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	if text then
		label(f, text, { Font = FONT_BOLD, Size = 10, Role = "SubText", Box = udim2New(1, -4, 1, 0), Pos = udim2FromOffset(2, 2) })
	else
		local l = make("Frame", { Size = udim2New(1, 0, 0, 1), Position = udim2FromScale(0, 0.5), BorderSizePixel = 0, BackgroundTransparency = 0.45, Parent = f })
		bind(l, "BackgroundColor3", "Stroke")
	end
	indexItem(self, f, text)
	return f
end

function Section:AddButton(o)
	local h = o.Desc and ROW_DESC_H or ROW_H
	local f = card(self.Frame, h)
	label(f, o.Name, { Box = udim2New(1, -42, 0, 16), Pos = udim2FromOffset(12, o.Desc and 6 or floor((h - 16) / 2)), Truncate = true })
	if o.Desc then
		label(f, o.Desc, { Font = FONT_REG, Box = udim2New(1, -42, 0, 14), Pos = udim2FromOffset(12, 23), Size = 11, Role = "SubText", Truncate = true })
	end
	local chevHolder, armL, armR = makeChevron(f, udim2New(1, -18, 0.5, 0), 2)
	chevHolder.Rotation = -90
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.MouseEnter:Connect(function()
		tween(armL, { BackgroundColor3 = C("Text") }, FAST)
		tween(armR, { BackgroundColor3 = C("Text") }, FAST)
		tween(chevHolder, { Position = udim2New(1, -16, 0.5, 0) }, FAST)
	end)
	hit.MouseLeave:Connect(function()
		tween(armL, { BackgroundColor3 = C("SubText") }, FAST)
		tween(armR, { BackgroundColor3 = C("SubText") }, FAST)
		tween(chevHolder, { Position = udim2New(1, -18, 0.5, 0) }, FAST)
	end)
	hit.MouseButton1Click:Connect(function()
		ripple(f)
		if o.Callback then task.spawn(o.Callback) end
	end)
	indexItem(self, f, (o.Name or "") .. " " .. (o.Desc or ""))
	return { Fire = function() if o.Callback then task.spawn(o.Callback) end end }
end

function Section:AddToggle(o)
	local state = o.Default == true
	local h = o.Desc and ROW_DESC_H or ROW_H
	local f = card(self.Frame, h)
	label(f, o.Name, { Box = udim2New(1, -60, 0, 16), Pos = udim2FromOffset(12, o.Desc and 6 or floor((h - 16) / 2)), Truncate = true })
	if o.Desc then
		label(f, o.Desc, { Font = FONT_REG, Box = udim2New(1, -60, 0, 14), Pos = udim2FromOffset(12, 23), Size = 11, Role = "SubText", Truncate = true })
	end
	local trackF = make("Frame", { Size = udim2FromOffset(32, 18), AnchorPoint = Vector2.new(1, 0.5), Position = udim2New(1, -11, 0.5, 0), BorderSizePixel = 0, Parent = f })
	pill(trackF)
	local trackStroke = make("UIStroke", { Thickness = 1, ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = trackF })
	local knob = make("Frame", {
		Size = udim2FromOffset(12, 12), AnchorPoint = Vector2.new(0, 0.5), BorderSizePixel = 0,
		Position = state and udim2New(0, 17, 0.5, 0) or udim2New(0, 3, 0.5, 0), ZIndex = 2, Parent = trackF,
	})
	pill(knob)

	local function paint(t)
		tween(trackF, { BackgroundColor3 = state and C("Accent") or C("Background") }, t)
		tween(trackStroke, { Color = state and C("Accent") or C("Stroke"), Transparency = state and 0.15 or 0.35 }, t)
		tween(knob, {
			BackgroundColor3 = state and onAccent() or C("SubText"),
			Position = state and udim2New(0, 17, 0.5, 0) or udim2New(0, 3, 0.5, 0),
		}, t)
	end
	reg(paint)

	local obj = {}
	function obj.Set(v, silent)
		state = v and true or false
		paint(FAST)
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
	local f = card(self.Frame, IsMobile and 48 or 44)
	f.ClipsDescendants = false
	label(f, o.Name, { Box = udim2New(1, -84, 0, 16), Pos = udim2FromOffset(12, 6), Truncate = true })
	local val = make("TextBox", {
		Size = udim2FromOffset(54, 18), Position = udim2New(1, -65, 0, 5), Text = "", Font = FONT_MONO, TextSize = 11,
		ClearTextOnFocus = false, BorderSizePixel = 0, Parent = f,
	})
	bind(val, "BackgroundColor3", "Background")
	bind(val, "TextColor3", "SubText")
	round(val, 4)
	local vs = outline(val, "Stroke", 1, 0.55)
	local tr = make("Frame", { Size = udim2New(1, -24, 0, 4), Position = udim2FromOffset(12, 31), BorderSizePixel = 0, Parent = f })
	pill(tr)
	bind(tr, "BackgroundColor3", "Background")
	outline(tr, "Stroke", 1, 0.65)
	local fill = make("Frame", { Size = udim2FromScale(0, 1), BorderSizePixel = 0, Parent = tr })
	pill(fill)
	bind(fill, "BackgroundColor3", "Accent")
	local kSz = IsMobile and 13 or 10
	local knob = make("Frame", { Size = udim2FromOffset(kSz, kSz), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(1, 0.5), BorderSizePixel = 0, BackgroundColor3 = WHITE, ZIndex = 2, Parent = fill })
	pill(knob)
	outline(knob, "Accent", 1.5)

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
		tween(vs, { Color = C("Accent"), Transparency = 0.15 })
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

	local dragging = false
	local function fromX(x)
		local a = clamp((x - tr.AbsolutePosition.X) / max(1, tr.AbsoluteSize.X), 0, 1)
		obj.Set(minV + (maxV - minV) * a)
	end
	local hit = make("TextButton", { Size = udim2New(1, 0, 0, 22), Position = udim2FromOffset(0, 22), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = f })
	hover(hit, f)
	hit.InputBegan:Connect(function(i)
		if isPress(i) then dragging = true; fromX(i.Position.X) end
	end)
	connect(UserInputService.InputChanged, function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or i.UserInputType == Enum.UserInputType.Touch) then fromX(i.Position.X) end
	end)
	connect(UserInputService.InputEnded, function(i)
		if isPress(i) and dragging then dragging = false end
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
	local open, built, dirty = false, false, true
	local obj = {}

	local container = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = container })

	local head = card(container, ROW_H)
	head.LayoutOrder = 1
	if o.Name then label(head, o.Name, { Box = udim2New(0.48, -12, 1, 0), Pos = udim2FromOffset(12, 0), Truncate = true }) end
	local valLabel = label(head, "", {
		Box = o.Name and udim2New(0.52, -34, 1, 0) or udim2New(1, -40, 1, 0),
		Pos = o.Name and udim2New(0.48, 0, 0, 0) or udim2FromOffset(12, 0),
		AlignX = o.Name and Enum.TextXAlignment.Right or Enum.TextXAlignment.Left,
		Role = "SubText", Size = 11, Truncate = true,
	})
	local chev, armL, armR = makeChevron(head, udim2New(1, -18, 0.5, 0), 2)
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = head })
	hover(hit, head)

	local searchable = o.Search == true
	local panel, box, list
	local rowsD = {}

	local function isSel(opt) return multi and (current[opt] == true) or (opt == current) end
	local function listOut()
		if not multi then return current end
		local t = {}
		for i = 1, #options do
			local opt = options[i]
			if current[opt] then t[#t + 1] = opt end
		end
		return t
	end
	local function display()
		if multi then
			local t = listOut()
			for i = 1, #t do t[i] = tostring(t[i]) end
			return #t > 0 and table.concat(t, ", ") or "None"
		end
		return current ~= nil and tostring(current) or "None"
	end

	local function paintRow(r, t)
		local sel = isSel(r.opt)
		r.dot.BackgroundColor3 = C("Accent")
		tween(r.b, { BackgroundTransparency = sel and 0.90 or (r.hov and 0.45 or 1), BackgroundColor3 = sel and C("Accent") or C("Hover") }, t)
		tween(r.l, { TextColor3 = (sel or r.hov) and C("Text") or C("SubText") }, t)
		tween(r.dot, { BackgroundTransparency = sel and 0 or 1 }, t)
	end

	local setOpen
	local function applySearchFilter()
		if not built then return end
		local q = box and box.Text:lower() or ""
		local visibleCount = 0
		for i = 1, #rowsD do
			local r = rowsD[i]
			local show = (q == "" or r.low:find(q, 1, true) ~= nil)
			r.b.Visible = show
			if show then visibleCount += 1 end
		end
		return visibleCount
	end

	local function dims(visCount)
		local n = visCount or max(#options, 1)
		local listH = min(max(n, 1) * 24 + 4, 144)
		local top = searchable and 35 or 6
		return listH, top, top + listH + 6
	end

	local function rebuildRows()
		if not built then return end
		for i = 1, #rowsD do rowsD[i].b:Destroy() end
		table.clear(rowsD)
		for i = 1, #options do
			local opt = options[i]
			local s = tostring(opt)
			local b = make("TextButton", { Size = udim2New(1, 0, 0, 22), Text = "", AutoButtonColor = false, BorderSizePixel = 0, BackgroundTransparency = 1, LayoutOrder = i, Parent = list })
			make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = b })
			local dot = make("Frame", { Size = udim2FromOffset(5, 5), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 7, 0.5, 0), BorderSizePixel = 0, BackgroundTransparency = 1, Parent = b })
			pill(dot)
			local l = make("TextLabel", {
				Size = udim2New(1, -24, 1, 0), Position = udim2FromOffset(18, 0), BackgroundTransparency = 1, Text = s,
				Font = FONT_MED, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, Parent = b,
			})
			local r = { b = b, l = l, dot = dot, opt = opt, low = s:lower(), hov = false }
			rowsD[#rowsD + 1] = r
			paintRow(r, false)
			b.MouseEnter:Connect(function() r.hov = true; paintRow(r) end)
			b.MouseLeave:Connect(function() r.hov = false; paintRow(r) end)
			b.MouseButton1Click:Connect(function()
				if multi then
					current[opt] = (not current[opt]) or nil
					obj._changed()
					paintRow(r)
				else
					obj.Set(opt)
					setOpen(false)
				end
			end)
		end
		dirty = false
	end

	local function ensurePanel()
		if built then return end
		built = true
		panel = make("Frame", { Size = udim2New(1, 0, 0, 0), Visible = false, BorderSizePixel = 0, ClipsDescendants = true, LayoutOrder = 2, Parent = container })
		bind(panel, "BackgroundColor3", "Surface")
		outline(panel, "Stroke", 1, 0.45)
		round(panel, 6)

		if searchable then
			box = make("TextBox", {
				Size = udim2New(1, -12, 0, 24), Position = udim2FromOffset(6, 6), Text = "", PlaceholderText = "Filter options...",
				ClearTextOnFocus = false, Font = FONT_REG, TextSize = 11, BorderSizePixel = 0, TextXAlignment = Enum.TextXAlignment.Left, Parent = panel,
			})
			make("UIPadding", { PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8), Parent = box })
			bind(box, "BackgroundColor3", "Background")
			bind(box, "TextColor3", "Text")
			bind(box, "PlaceholderColor3", "SubText")
			round(box, 4)
			local bs = outline(box, "Stroke", 1, 0.5)
			box.Focused:Connect(function() tween(bs, { Color = C("Accent"), Transparency = 0.15 }) end)
			box.FocusLost:Connect(function() tween(bs, { Color = C("Stroke"), Transparency = 0.5 }) end)
			box:GetPropertyChangedSignal("Text"):Connect(function()
				if open then
					local vis = applySearchFilter()
					local listH, top, fullH = dims(vis)
					list.Size = udim2New(1, -12, 0, listH)
					list.Position = udim2FromOffset(6, top)
					panel.Size = udim2New(1, 0, 0, fullH)
				end
			end)
		end

		list = make("ScrollingFrame", {
			Size = udim2New(1, -12, 0, 0), Position = udim2FromOffset(6, 6), BackgroundTransparency = 1, BorderSizePixel = 0,
			ScrollBarThickness = 2, CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = panel,
		})
		bind(list, "ScrollBarImageColor3", "Stroke")
		make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = list })

		reg(function(t)
			if open then
				for i = 1, #rowsD do pcall(paintRow, rowsD[i], t) end
			end
		end)
	end

	function setOpen(v)
		open = v
		tween(chev, { Rotation = v and 180 or 0 }, FAST)
		tween(armL, { BackgroundColor3 = v and C("Accent") or C("SubText") }, FAST)
		tween(armR, { BackgroundColor3 = v and C("Accent") or C("SubText") }, FAST)
		if v then
			ensurePanel()
			if dirty then rebuildRows() else for i = 1, #rowsD do paintRow(rowsD[i], false) end end
			local vis = applySearchFilter()
			local listH, top, fullH = dims(vis)
			list.Size = udim2New(1, -12, 0, listH)
			list.Position = udim2FromOffset(6, top)
			panel.Visible = true
			panel.Size = udim2New(1, 0, 0, 0)
			tween(panel, { Size = udim2New(1, 0, 0, fullH) }, SMOOTH)
		elseif built then
			tween(panel, { Size = udim2New(1, 0, 0, 0) }, FAST)
			task.delay(0.13, function() if not open and panel then panel.Visible = false end end)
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
		if built and open then for i = 1, #rowsD do paintRow(rowsD[i]) end end
		obj._changed(silent)
	end
	function obj.Get() return listOut() end
	function obj.Refresh(newOpts, keep)
		options = newOpts or {}
		dirty = true
		if not keep then
			if multi then current = {} else current = options[1] end
		elseif not multi and current ~= nil and not table.find(options, current) then
			current = options[1]
		end
		obj._changed(true)
		if built and open then
			rebuildRows()
			local vis = applySearchFilter()
			local listH, top, fullH = dims(vis)
			list.Size = udim2New(1, -12, 0, listH)
			list.Position = udim2FromOffset(6, top)
			tween(panel, { Size = udim2New(1, 0, 0, fullH) }, SLOW)
		end
	end
	obj._changed(true)

	hit.MouseButton1Click:Connect(function() ripple(head); setOpen(not open) end)
	indexItem(self, container, o.Name)
	return obj
end

function Section:AddColorPicker(o)
	local h, s, v = (o.Default or WHITE):ToHSV()
	local open, built = false, false
	local obj = {}
	local PH = 148

	local container = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = container })

	local head = card(container, ROW_H)
	head.LayoutOrder = 1
	label(head, o.Name, { Box = udim2New(1, -104, 1, 0), Pos = udim2FromOffset(12, 0), Truncate = true })
	local hexPreview = label(head, "", { Font = FONT_MONO, Box = udim2FromOffset(58, ROW_H), Pos = udim2New(1, -96, 0, 0), AlignX = Enum.TextXAlignment.Right, Role = "SubText", Size = 10 })
	local swatch = make("Frame", { Size = udim2FromOffset(22, 14), AnchorPoint = Vector2.new(1, 0.5), Position = udim2New(1, -11, 0.5, 0), BorderSizePixel = 0, BackgroundColor3 = Color3.fromHSV(h, s, v), Parent = head })
	round(swatch, 4)
	outline(swatch, "Stroke", 1, 0.35)
	local hit = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 3, Parent = head })
	hover(hit, head)

	local panel, sv, svCursor, hue, hueCursor, hex

	local function apply(silent)
		local col = Color3.fromHSV(h, s, v)
		local hx = "#" .. string.upper(col:ToHex())
		swatch.BackgroundColor3 = col
		hexPreview.Text = hx
		if built then
			sv.BackgroundColor3 = Color3.fromHSV(h, 1, 1)
			svCursor.Position = udim2FromScale(s, 1 - v)
			hueCursor.Position = udim2FromScale(0.5, h)
			if not hex:IsFocused() then hex.Text = hx end
		end
		if not silent and o.Callback then o.Callback(col) end
	end

	local function ensurePanel()
		if built then return end
		built = true
		panel = make("Frame", { Size = udim2New(1, 0, 0, 0), Visible = false, BorderSizePixel = 0, ClipsDescendants = true, LayoutOrder = 2, Parent = container })
		bind(panel, "BackgroundColor3", "Surface")
		outline(panel, "Stroke", 1, 0.45)
		round(panel, 6)

		sv = make("Frame", { Size = udim2New(1, -40, 0, 102), Position = udim2FromOffset(8, 8), BorderSizePixel = 0, BackgroundColor3 = Color3.fromHSV(h, 1, 1), Parent = panel })
		make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = sv })
		make("Frame", { Size = udim2FromScale(1, 1), BorderSizePixel = 0, BackgroundColor3 = WHITE, Parent = sv }, { make("UICorner", { CornerRadius = UDim.new(0, 4) }), make("UIGradient", { Transparency = NumberSequence.new(0, 1) }) })
		make("Frame", { Size = udim2FromScale(1, 1), BorderSizePixel = 0, BackgroundColor3 = c(0, 0, 0), Parent = sv }, { make("UICorner", { CornerRadius = UDim.new(0, 4) }), make("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0) }) })
		svCursor = make("Frame", { Size = udim2FromOffset(10, 10), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 3, Parent = sv })
		pill(svCursor)
		make("UIStroke", { Color = WHITE, Thickness = 1.5, Parent = svCursor })

		hue = make("Frame", { Size = udim2FromOffset(14, 102), Position = udim2New(1, -22, 0, 8), BorderSizePixel = 0, BackgroundColor3 = WHITE, Parent = panel })
		make("UICorner", { CornerRadius = UDim.new(0, 4), Parent = hue })
		make("UIGradient", {
			Rotation = 90,
			Color = ColorSequence.new({
				ckp(0, c(255, 0, 0)), ckp(0.17, c(255, 255, 0)), ckp(0.33, c(0, 255, 0)), ckp(0.5, c(0, 255, 255)),
				ckp(0.67, c(0, 0, 255)), ckp(0.83, c(255, 0, 255)), ckp(1, c(255, 0, 0)),
			}),
			Parent = hue,
		})
		hueCursor = make("Frame", { Size = udim2New(1, 4, 0, 3), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = hue })
		make("UICorner", { CornerRadius = UDim.new(0, 2), Parent = hueCursor })
		make("UIStroke", { Color = c(0, 0, 0), Thickness = 1, Transparency = 0.4, Parent = hueCursor })

		hex = make("TextBox", {
			Size = udim2New(1, -16, 0, 22), Position = udim2FromOffset(8, 118), Text = "", PlaceholderText = "#FFFFFF",
			ClearTextOnFocus = false, Font = FONT_MONO, TextSize = 11, BorderSizePixel = 0, Parent = panel,
		})
		bind(hex, "BackgroundColor3", "Background")
		bind(hex, "TextColor3", "Text")
		bind(hex, "PlaceholderColor3", "SubText")
		round(hex, 4)
		local hs = outline(hex, "Stroke", 1, 0.5)
		hex.Focused:Connect(function() tween(hs, { Color = C("Accent"), Transparency = 0.15 }) end)
		hex.FocusLost:Connect(function()
			tween(hs, { Color = C("Stroke"), Transparency = 0.5 })
			local txt = hex.Text:gsub("#", ""):gsub("%s", "")
			local ok, col = pcall(Color3.fromHex, txt)
			if ok and col and #txt == 6 then h, s, v = col:ToHSV(); apply() else apply(true) end
		end)

		local dragSV, dragH = false, false
		local function updSV(pos)
			s = clamp((pos.X - sv.AbsolutePosition.X) / max(1, sv.AbsoluteSize.X), 0, 1)
			v = 1 - clamp((pos.Y - sv.AbsolutePosition.Y) / max(1, sv.AbsoluteSize.Y), 0, 1)
			apply()
		end
		local function updH(pos)
			h = clamp((pos.Y - hue.AbsolutePosition.Y) / max(1, hue.AbsoluteSize.Y), 0, 0.999)
			apply()
		end
		sv.InputBegan:Connect(function(i) if isPress(i) then dragSV = true; updSV(i.Position) end end)
		hue.InputBegan:Connect(function(i) if isPress(i) then dragH = true; updH(i.Position) end end)
		connect(UserInputService.InputChanged, function(i)
			if i.UserInputType ~= Enum.UserInputType.MouseMovement and i.UserInputType ~= Enum.UserInputType.Touch then return end
			if dragSV then updSV(i.Position) elseif dragH then updH(i.Position) end
		end)
		connect(UserInputService.InputEnded, function(i) if isPress(i) then dragSV, dragH = false, false end end)
		apply(true)
	end

	apply(true)

	hit.MouseButton1Click:Connect(function()
		ripple(head)
		open = not open
		if open then
			ensurePanel()
			panel.Visible = true
			panel.Size = udim2New(1, 0, 0, 0)
			tween(panel, { Size = udim2New(1, 0, 0, PH) }, SMOOTH)
		elseif built then
			tween(panel, { Size = udim2New(1, 0, 0, 0) }, FAST)
			task.delay(0.13, function() if not open and panel then panel.Visible = false end end)
		end
	end)

	function obj.Set(col, silent) h, s, v = col:ToHSV(); apply(silent) end
	function obj.Get() return Color3.fromHSV(h, s, v) end
	indexItem(self, container, o.Name)
	return obj
end

function Section:AddTextbox(o)
	local f = card(self.Frame, ROW_H)
	label(f, o.Name, { Box = udim2New(0.46, -12, 1, 0), Pos = udim2FromOffset(12, 0), Truncate = true })
	local box = make("TextBox", {
		Size = udim2New(0.54, -14, 0, 22), Position = udim2New(0.46, 4, 0.5, -11), Text = o.Default or "", PlaceholderText = o.Placeholder or "",
		ClearTextOnFocus = false, Font = FONT_REG, TextSize = 11, BorderSizePixel = 0, ClipsDescendants = true, TextXAlignment = Enum.TextXAlignment.Left, Parent = f,
	})
	make("UIPadding", { PaddingLeft = UDim.new(0, 7), PaddingRight = UDim.new(0, 7), Parent = box })
	bind(box, "BackgroundColor3", "Background")
	bind(box, "TextColor3", "Text")
	bind(box, "PlaceholderColor3", "SubText")
	round(box, 4)
	local bs = outline(box, "Stroke", 1, 0.55)
	box.Focused:Connect(function() tween(bs, { Color = C("Accent"), Transparency = 0.15 }) end)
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
	label(f, o.Name, { Box = udim2New(1, -104, 1, 0), Pos = udim2FromOffset(12, 0), Truncate = true })
	local b = make("TextButton", {
		AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 20), AnchorPoint = Vector2.new(1, 0.5), Position = udim2New(1, -10, 0.5, 0),
		Text = key.Name, Font = FONT_MONO, TextSize = 10, AutoButtonColor = false, BorderSizePixel = 0, Parent = f,
	})
	make("UIPadding", { PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8), Parent = b })
	make("UISizeConstraint", { MinSize = Vector2.new(42, 20), Parent = b })
	bind(b, "BackgroundColor3", "Background")
	bind(b, "TextColor3", "SubText")
	round(b, 4)
	local bs = outline(b, "Stroke", 1, 0.5)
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
		tween(bs, { Color = C("Stroke"), Transparency = 0.5 })
		tween(b, { TextColor3 = C("SubText") })
	end)
	indexItem(self, f, o.Name)
	return { Set = function(k) key = k; b.Text = k.Name end, Get = function() return key end }
end

function Section:AddProgress(o)
	o = o or {}
	local maxV = o.Max or 100
	local value = clamp(o.Default or 0, 0, maxV)
	local f = card(self.Frame, 40)
	label(f, o.Name or "Progress", { Box = udim2New(1, -76, 0, 16), Pos = udim2FromOffset(12, 5), Truncate = true })
	local val = label(f, "", { Font = FONT_MONO, Box = udim2FromOffset(60, 16), Pos = udim2New(1, -72, 0, 5), AlignX = Enum.TextXAlignment.Right, Role = "SubText", Size = 11 })
	local tr = make("Frame", { Size = udim2New(1, -24, 0, 4), Position = udim2FromOffset(12, 27), BorderSizePixel = 0, Parent = f })
	pill(tr)
	bind(tr, "BackgroundColor3", "Background")
	local fill = make("Frame", { Size = udim2FromScale(0, 1), BorderSizePixel = 0, Parent = tr })
	pill(fill)
	bind(fill, "BackgroundColor3", "Accent")
	local obj = {}
	function obj.Set(x)
		value = clamp(tonumber(x) or 0, 0, maxV)
		tween(fill, { Size = udim2FromScale(value / maxV, 1) }, SMOOTH)
		val.Text = (o.Percent ~= false) and (floor(value / maxV * 100 + 0.5) .. "%") or string.format("%g / %g", value, maxV)
	end
	function obj.Get() return value end
	obj.Set(value)
	indexItem(self, f, o.Name)
	return obj
end

function Section:AddThemeGallery(o)
	o = o or {}
	local wrap = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(self.Frame), Parent = self.Frame })
	local cols = IsMobile and 2 or 3
	make("UIGridLayout", { CellSize = udim2New(1 / cols, -4, 0, 30), CellPadding = udim2FromOffset(5, 5), SortOrder = Enum.SortOrder.LayoutOrder, Parent = wrap })
	local tiles = {}
	local populated = false

	local function paintSelected()
		if not populated then return end
		for name, e in pairs(tiles) do
			if e.st and e.st.Parent then
				local sel = name == State.Theme
				e.st.Thickness = sel and 1.5 or 1
				e.st.Color = sel and C("Accent") or e.base
				e.st.Transparency = sel and 0 or 0.45
			end
		end
	end

	local function populate()
		populated = true
		for _, ch in ipairs(wrap:GetChildren()) do
			if ch:IsA("TextButton") then ch:Destroy() end
		end
		table.clear(tiles)
		for i = 1, #ThemeNames do
			local name = ThemeNames[i]
			local th = Themes[name]
			if th then
				local t = make("TextButton", { Text = "", AutoButtonColor = false, BackgroundColor3 = th.Surface or c(20, 20, 24), BorderSizePixel = 0, LayoutOrder = i, Parent = wrap })
				make("UICorner", { CornerRadius = UDim.new(0, 5), Parent = t })
				local st = make("UIStroke", { Thickness = 1, Color = th.Stroke or c(50, 50, 60), ApplyStrokeMode = Enum.ApplyStrokeMode.Border, Parent = t })
				local dot = make("Frame", { Size = udim2FromOffset(8, 8), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 8, 0.5, 0), BorderSizePixel = 0, BackgroundColor3 = th.Accent or WHITE, Parent = t })
				pill(dot)
				make("TextLabel", {
					Size = udim2New(1, -24, 1, 0), Position = udim2FromOffset(21, 0), BackgroundTransparency = 1, Text = name,
					Font = FONT_MED, TextSize = 10, TextColor3 = th.Text or WHITE, TextXAlignment = Enum.TextXAlignment.Left,
					TextTruncate = Enum.TextTruncate.AtEnd, Parent = t,
				})
				t.MouseEnter:Connect(function() tween(t, { BackgroundColor3 = th.Hover or th.Element }, FAST) end)
				t.MouseLeave:Connect(function() tween(t, { BackgroundColor3 = th.Surface }, FAST) end)
				t.MouseButton1Click:Connect(function() if o.Callback then o.Callback(name) end end)
				tiles[name] = { st = st, base = th.Stroke or c(50, 50, 60) }
			end
		end
		paintSelected()
	end

	local tabPage = self.Tab and self.Tab.page
	if tabPage and not tabPage.Visible then
		local visCon
		visCon = tabPage:GetPropertyChangedSignal("Visible"):Connect(function()
			if tabPage.Visible and not populated then
				if visCon then visCon:Disconnect() end
				populate()
			end
		end)
	else
		task.defer(populate)
	end

	reg(paintSelected)
	galleryHooks[#galleryHooks + 1] = function()
		if wrap.Parent and populated then populate() end
	end
	indexItem(self, wrap, "theme gallery " .. table.concat(ThemeNames, " "))
	return { Frame = wrap, Rebuild = populate }
end

--------------------------------------------------------------------------------
-- window & custom theme management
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
	if State.Theme == name and Registry.window then
		Registry.window:SetTheme("Versik")
	end
	fireGalleryHooks()
	saveSoon()
	return true
end

local KindColor = { Success = c(52, 211, 153), Warning = c(245, 158, 11), Error = c(239, 68, 68) }

-- Cached character movement check (zero per-frame FindFirstChild calls)
local cachedHum, cachedRoot = nil, nil
local function bindCharacter(char)
	cachedHum, cachedRoot = nil, nil
	if not char then return end
	cachedHum = char:FindFirstChildOfClass("Humanoid")
	cachedRoot = char:FindFirstChild("HumanoidRootPart")
	char.ChildAdded:Connect(function(ch)
		if ch:IsA("Humanoid") then cachedHum = ch
		elseif ch.Name == "HumanoidRootPart" and ch:IsA("BasePart") then cachedRoot = ch end
	end)
end
if LocalPlayer.Character then bindCharacter(LocalPlayer.Character) end
LocalPlayer.CharacterAdded:Connect(bindCharacter)
LocalPlayer.CharacterRemoving:Connect(function() cachedHum, cachedRoot = nil, nil end)

local function isCharacterMoving()
	if cachedHum and cachedHum.Parent and cachedHum.MoveDirection.Magnitude > 0.05 then return true end
	if cachedRoot and cachedRoot.Parent then
		local vel = cachedRoot.AssemblyLinearVelocity
		if (vel.X * vel.X + vel.Z * vel.Z) > 2.25 or abs(vel.Y) > 2.5 then return true end
	end
	return false
end

function Lib:CreateWindow(cfg)
	cfg = cfg or {}
	if cfg.Image == nil or cfg.Image == "" then cfg.Image = LOGO_URL end

	for i = 1, #conns do conns[i]:Disconnect() end
	table.clear(conns)
	table.clear(bInst); table.clear(bProp); table.clear(bRole)
	table.clear(refreshers); table.clear(corners); table.clear(glassList); table.clear(spinners); table.clear(galleryHooks)
	for i = 1, #Registry.extra do pcall(function() Registry.extra[i]:Destroy() end) end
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
	State.Opacity = clamp(L.opacity, 0.25, 1)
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
	local W, H = IsMobile and 548 or 748, IsMobile and 332 or 456
	local TOP_H = IsMobile and 42 or 46
	local visible, alive, transitioning = true, true, true
	local curMoveFade = 0
	local Window = {}
	local themeHooks = {}

	local function baseScale() return State.Scale * fit(W, H) end

	local gui = make("ScreenGui", { Name = "VersikUI", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 100, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	Window.Gui = gui

	local blur = make("BlurEffect", { Name = "VersikBlur", Size = 0, Enabled = false, Parent = Lighting })
	Registry.extra[#Registry.extra + 1] = blur

	local holder = make("Frame", { Name = "Holder", Size = udim2FromOffset(W, H), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 2, Parent = gui })
	local scaler = make("UIScale", { Scale = baseScale() * 0.96, Parent = holder })

	local glowImg = make("ImageLabel", {
		Name = "Glow", Image = "rbxassetid://6015897843", ImageTransparency = 1, ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(49, 49, 450, 450),
		Size = udim2New(1, 72, 1, 72), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 0, Visible = L.glow, Parent = holder,
	})
	bind(glowImg, "ImageColor3", "Accent")
	local shadow = make("ImageLabel", {
		Name = "Shadow", Image = "rbxassetid://6015897843", ImageColor3 = c(0, 0, 0), ImageTransparency = 1, ScaleType = Enum.ScaleType.Slice, SliceCenter = Rect.new(49, 49, 450, 450),
		Size = udim2New(1, 42, 1, 42), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2New(0.5, 0, 0.5, 6), BackgroundTransparency = 1, ZIndex = 0, Parent = holder,
	})

	-- Native Frame body for razor-sharp text & 1px borders (no CanvasGroup texture blur)
	local body = make("Frame", { Name = "Body", Size = udim2FromScale(1, 1), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 1, Parent = holder })
	bind(body, "BackgroundColor3", "Background")
	registerGlass(body, 1)
	round(body, 8)

	local border = make("Frame", { Name = "Border", Size = udim2FromScale(1, 1), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 4, Parent = holder })
	round(border, 8)
	local borderStroke = spinStroke(border, 1.2, 0.22)

	local sideW = IsMobile and 130 or 164
	local vBackdrop = buildVersikBackground(body, sideW, TOP_H)

	local side = make("Frame", { Size = udim2New(0, sideW, 1, -(TOP_H + 1)), Position = udim2FromOffset(0, TOP_H + 1), BorderSizePixel = 0, ZIndex = 1, Parent = body })
	bind(side, "BackgroundColor3", "Surface")
	registerGlass(side, 0.94)

	local function applyMoveOpacity(mf)
		local op = State.Opacity * (1 - mf * 0.75)
		body.BackgroundTransparency = clamp(1 - op, 0, 0.94)
		side.BackgroundTransparency = clamp(1 - op * 0.94, 0, 0.96)
		shadow.ImageTransparency = clamp(0.46 + mf * 0.44, 0, 1)
		if L.glow then glowImg.ImageTransparency = clamp(0.86 + mf * 0.12, 0, 1) end
		borderStroke.Transparency = clamp((L.border and 0.15 or 0.22) + mf * 0.5, 0, 1)
	end

	local function extras(show, info)
		local mf = show and curMoveFade or 0
		tween(shadow, { ImageTransparency = show and clamp(0.46 + mf * 0.44, 0, 1) or 1 }, info)
		glowImg.Visible = L.glow
		if L.glow then
			tween(glowImg, { ImageTransparency = show and clamp(0.86 + mf * 0.12, 0, 1) or 1 }, info)
		end
		tween(borderStroke, { Transparency = show and clamp((L.border and 0.15 or 0.22) + mf * 0.5, 0, 1) or 1 }, info)
		blur.Enabled = L.blur and show
		tween(blur, { Size = (show and L.blur) and 10 or 0 }, info)
	end

	local launcher, launchScale
	local function setVisible(v)
		visible = v
		transitioning = true
		if v then
			holder.Visible = true
			launcher.Visible = false
			scaler.Scale = baseScale() * 0.96
			applyMoveOpacity(curMoveFade)
			tween(scaler, { Scale = baseScale() }, SPRING)
			extras(true, SLOW)
			task.delay(0.20, function()
				if alive and visible then transitioning = false end
			end)
		else
			tween(scaler, { Scale = baseScale() * 0.96 }, FAST)
			extras(false, FAST)
			task.delay(0.13, function()
				if alive and not visible then
					holder.Visible = false
					launcher.Visible = true
					launchScale.Scale = 0.85
					tween(launchScale, { Scale = 1 }, SPRING)
				end
			end)
		end
	end

	local function destroy()
		if not alive then return end
		alive = false
		for i = 1, #conns do conns[i]:Disconnect() end
		table.clear(conns)
		for i = 1, #Registry.extra do pcall(function() Registry.extra[i]:Destroy() end) end
		table.clear(Registry.extra)
		gui:Destroy()
	end

	local cam = workspace.CurrentCamera
	if cam then
		connect(cam:GetPropertyChangedSignal("ViewportSize"), function()
			if visible then scaler.Scale = baseScale() end
		end)
	end

	-- Clean Header Bar
	local top = make("Frame", { Size = udim2New(1, 0, 0, TOP_H), BackgroundTransparency = 1, ZIndex = 2, Parent = body })
	local _, logoText = logoTile(top, 22, 5, letter, cfg.Image, udim2FromOffset(13, floor((TOP_H - 22) / 2)), 12)
	local titleW = IsMobile and 130 or 210
	local titleRow = make("Frame", { Size = udim2FromOffset(titleW, TOP_H), Position = udim2FromOffset(43, 0), BackgroundTransparency = 1, ZIndex = 2, Parent = top })
	make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, VerticalAlignment = Enum.VerticalAlignment.Center, Padding = UDim.new(0, 7), SortOrder = Enum.SortOrder.LayoutOrder, Parent = titleRow })
	local titleL = label(titleRow, title, { Font = FONT_BOLD, Size = 13, Box = udim2FromOffset(0, 18), Auto = Enum.AutomaticSize.X, Z = 2 })
	titleL.LayoutOrder = 1
	local subTag = make("Frame", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 18), BorderSizePixel = 0, LayoutOrder = 2, ZIndex = 2, Parent = titleRow })
	bind(subTag, "BackgroundColor3", "Element")
	round(subTag, 4)
	outline(subTag, "Stroke", 1, 0.55)
	make("UIPadding", { PaddingLeft = UDim.new(0, 6), PaddingRight = UDim.new(0, 6), Parent = subTag })
	label(subTag, cfg.Subtitle or ("v" .. Lib.Version), { Font = FONT_MONO, Size = 10, Role = "SubText", Box = udim2FromOffset(0, 18), Auto = Enum.AutomaticSize.X, Z = 2 })

	local topLine = make("Frame", { Size = udim2New(1, 0, 0, 1), Position = udim2FromOffset(0, TOP_H), BorderSizePixel = 0, BackgroundTransparency = 0.35, ZIndex = 2, Parent = body })
	bind(topLine, "BackgroundColor3", "Stroke")

	-- Clean Search Input with "/" shortcut hint
	local searchW = IsMobile and 126 or 190
	local search = make("Frame", { Size = udim2FromOffset(searchW, 26), Position = udim2New(1, -(searchW + 102), 0, floor((TOP_H - 26) / 2)), BorderSizePixel = 0, ZIndex = 2, Parent = top })
	bind(search, "BackgroundColor3", "Surface")
	round(search, 5)
	local searchStroke = outline(search, "Stroke", 1, 0.45)
	local glass = make("Frame", { Size = udim2FromOffset(7, 7), Position = udim2FromOffset(9, 8), BackgroundTransparency = 1, ZIndex = 2, Parent = search })
	pill(glass)
	outline(glass, "SubText", 1.3)
	local handle = make("Frame", { Size = udim2FromOffset(1.5, 4), Position = udim2FromOffset(16, 14), Rotation = -45, BorderSizePixel = 0, ZIndex = 2, Parent = search })
	bind(handle, "BackgroundColor3", "SubText")
	local sBox = make("TextBox", {
		Size = udim2New(1, IsMobile and -28 or -46, 1, 0), Position = udim2FromOffset(24, 0), BackgroundTransparency = 1, Text = "", PlaceholderText = "Search...",
		ClearTextOnFocus = false, Font = FONT_REG, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, ClipsDescendants = true, ZIndex = 2, Parent = search,
	})
	bind(sBox, "TextColor3", "Text")
	bind(sBox, "PlaceholderColor3", "SubText")
	local slashHint
	if not IsMobile then
		slashHint = make("Frame", { Size = udim2FromOffset(16, 16), AnchorPoint = Vector2.new(1, 0.5), Position = udim2New(1, -5, 0.5, 0), BorderSizePixel = 0, ZIndex = 2, Parent = search })
		bind(slashHint, "BackgroundColor3", "Element")
		round(slashHint, 3)
		outline(slashHint, "Stroke", 1, 0.55)
		label(slashHint, "/", { Font = FONT_MONO, Size = 10, Role = "SubText", AlignX = Enum.TextXAlignment.Center, Z = 2 })
	end
	sBox.Focused:Connect(function()
		tween(searchStroke, { Color = C("Accent"), Transparency = 0.1 }, FAST)
		if slashHint then slashHint.Visible = false end
	end)
	sBox.FocusLost:Connect(function()
		tween(searchStroke, { Color = C("Stroke"), Transparency = 0.45 }, FAST)
		if slashHint and sBox.Text == "" then slashHint.Visible = true end
	end)

	local function winBtn(x, draw, cb, danger)
		local b = make("TextButton", { Size = udim2FromOffset(26, 26), Position = udim2New(1, x, 0, floor((TOP_H - 26) / 2)), Text = "", AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 2, Parent = top })
		bind(b, "BackgroundColor3", "Surface")
		round(b, 5)
		outline(b, "Stroke", 1, 0.45)
		local icons = draw(b)
		b.MouseEnter:Connect(function()
			tween(b, { BackgroundColor3 = danger and c(220, 38, 38) or C("Hover") }, FAST)
			for i = 1, #icons do tween(icons[i], { BackgroundColor3 = danger and WHITE or C("Text") }, FAST) end
		end)
		b.MouseLeave:Connect(function()
			tween(b, { BackgroundColor3 = C("Surface") }, FAST)
			for i = 1, #icons do tween(icons[i], { BackgroundColor3 = C("SubText") }, FAST) end
		end)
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
		local box = make("Frame", { Size = udim2FromOffset(min(308, W - 40), 0), AutomaticSize = Enum.AutomaticSize.Y, AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, ZIndex = 51, Parent = overlay })
		bind(box, "BackgroundColor3", "Surface")
		round(box, 8)
		outline(box, "Stroke", 1, 0.25)
		local bs = make("UIScale", { Scale = 0.94, Parent = box })
		local inner = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, ZIndex = 52, Parent = box })
		make("UIPadding", { PaddingTop = UDim.new(0, 16), PaddingBottom = UDim.new(0, 14), PaddingLeft = UDim.new(0, 16), PaddingRight = UDim.new(0, 16), Parent = inner })
		make("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder, Parent = inner })
		local tl = label(inner, o.Title or "Confirm", { Font = FONT_BOLD, Size = 14, Box = udim2New(1, 0, 0, 18), Z = 52 })
		tl.LayoutOrder = 1
		local cl = label(inner, o.Content or "", { Font = FONT_REG, Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y, Z = 52 })
		cl.LayoutOrder = 2
		local row = make("Frame", { Size = udim2New(1, 0, 0, 34), BackgroundTransparency = 1, LayoutOrder = 3, ZIndex = 52, Parent = inner })
		make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, HorizontalAlignment = Enum.HorizontalAlignment.Right, VerticalAlignment = Enum.VerticalAlignment.Bottom, Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, Parent = row })

		local closed = false
		local function close()
			if closed then return end
			closed = true
			tween(overlay, { BackgroundTransparency = 1 }, FAST)
			tween(bs, { Scale = 0.95 }, FAST)
			task.delay(0.13, function() overlay:Destroy() end)
		end
		for i, b in ipairs(o.Buttons or { { Title = "OK" } }) do
			local btn = make("TextButton", { Size = udim2FromOffset(82, 28), Text = "", AutoButtonColor = false, BorderSizePixel = 0, LayoutOrder = i, ZIndex = 52, Parent = row })
			round(btn, 5)
			local bl = label(btn, b.Title or "OK", { Font = FONT_MED, Size = 11, AlignX = Enum.TextXAlignment.Center, Role = b.Primary and false or "Text", Z = 53 })
			if b.Primary then
				bind(btn, "BackgroundColor3", "Accent")
				reg(function(t) tween(bl, { TextColor3 = onAccent() }, t) end)
			else
				bind(btn, "BackgroundColor3", "Element")
				outline(btn, "Stroke", 1, 0.45)
			end
			btn.MouseButton1Click:Connect(function()
				close()
				if b.Callback then task.spawn(b.Callback) end
			end)
		end
		tween(overlay, { BackgroundTransparency = 0.55 }, FAST)
		tween(bs, { Scale = 1 }, SPRING)
		return { Close = close }
	end

	local function askClose()
		if cfg.ConfirmClose == false then return destroy() end
		Window:Dialog({
			Title = "Unload " .. title .. "?",
			Content = "This closes the interface and disables active modules.",
			Buttons = { { Title = "Cancel" }, { Title = "Unload", Primary = true, Callback = destroy } },
		})
	end

	winBtn(-36, function(b) return { bar(b, 10, 45), bar(b, 10, -45) } end, askClose, true)
	winBtn(-66, function(b) return { bar(b, 10, 0) } end, function() setVisible(false) end)
	winBtn(-96, function(b)
		local dot = make("Frame", { Size = udim2FromOffset(8, 8), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, ZIndex = 2, Parent = b })
		pill(dot)
		bind(dot, "BackgroundColor3", "Accent")
		return {}
	end, function()
		local idx = table.find(ThemeNames, State.Theme) or 0
		Window:SetTheme(ThemeNames[idx % #ThemeNames + 1])
	end)
	makeDraggable(top, holder)

	-- Sidebar Layout
	local sideBorder = make("Frame", { Size = udim2New(0, 1, 1, -(TOP_H + 1)), Position = udim2FromOffset(sideW, TOP_H + 1), BorderSizePixel = 0, BackgroundTransparency = 0.35, ZIndex = 2, Parent = body })
	bind(sideBorder, "BackgroundColor3", "Stroke")

	local pcardH = IsMobile and 40 or 44
	local tabsFrame = make("ScrollingFrame", {
		Size = udim2New(1, -14, 1, -(pcardH + 20)), Position = udim2FromOffset(7, 8), BackgroundTransparency = 1, BorderSizePixel = 0,
		ScrollBarThickness = 2, CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
		ScrollingDirection = Enum.ScrollingDirection.Y, ElasticBehavior = Enum.ElasticBehavior.Never, Parent = side,
	})
	bind(tabsFrame, "ScrollBarImageColor3", "Stroke")
	make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = tabsFrame })

	local pcard = make("Frame", { Size = udim2New(1, -14, 0, pcardH), Position = udim2New(0, 7, 1, -(pcardH + 7)), BorderSizePixel = 0, Parent = side })
	bind(pcard, "BackgroundColor3", "Element")
	round(pcard, 6)
	outline(pcard, "Stroke", 1, 0.55)
	local avSz = IsMobile and 24 or 26
	local avatar = make("ImageLabel", { Size = udim2FromOffset(avSz, avSz), Position = udim2FromOffset(8, floor((pcardH - avSz) / 2)), BorderSizePixel = 0, Parent = pcard })
	bind(avatar, "BackgroundColor3", "Surface")
	pill(avatar)
	outline(avatar, "Stroke", 1, 0.4)
	local online = make("Frame", { Size = udim2FromOffset(6, 6), Position = udim2FromOffset(8 + avSz - 5, floor((pcardH + avSz) / 2) - 5), BackgroundColor3 = c(52, 211, 153), BorderSizePixel = 0, ZIndex = 2, Parent = pcard })
	pill(online)
	outline(online, "Element", 1.4)
	label(pcard, LocalPlayer.DisplayName, { Font = FONT_BOLD, Size = 11, Box = udim2New(1, -(avSz + 18), 0, 14), Pos = udim2FromOffset(avSz + 15, 7), Truncate = true })
	label(pcard, "@" .. LocalPlayer.Name, { Font = FONT_REG, Size = 10, Role = "SubText", Box = udim2New(1, -(avSz + 18), 0, 13), Pos = udim2FromOffset(avSz + 15, 21), Truncate = true })
	task.spawn(function()
		local ok, img = pcall(Players.GetUserThumbnailAsync, Players, LocalPlayer.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
		if ok and avatar.Parent then avatar.Image = img end
	end)

	local pages = make("Frame", { Size = udim2New(1, -(sideW + 20), 1, -(TOP_H + 16)), Position = udim2FromOffset(sideW + 12, TOP_H + 10), BackgroundTransparency = 1, ClipsDescendants = true, ZIndex = 2, Parent = body })

	local query = ""
	local currentTab
	local function applyFilter(tab)
		if not tab then return end
		local empty = (query == "")
		local items = tab.items
		for i = 1, #items do
			local it = items[i]
			if it.f.Parent then
				it.f.Visible = empty or it.name:find(query, 1, true) ~= nil or it.sec.title:find(query, 1, true) ~= nil
			end
		end
		local sections = tab.sections
		for i = 1, #sections do
			local s = sections[i]
			if empty then
				s.Container.Visible = true
			else
				local any = s.title:find(query, 1, true) ~= nil
				if not any then
					for j = 1, #items do
						local it = items[j]
						if it.sec == s and it.f.Visible then any = true; break end
					end
				end
				s.Container.Visible = any
			end
		end
	end
	sBox:GetPropertyChangedSignal("Text"):Connect(function()
		query = string.lower(sBox.Text)
		if slashHint then slashHint.Visible = (query == "" and not sBox:IsFocused()) end
		applyFilter(currentTab)
	end)

	local tabs = {}
	function Window:AddTab(name, icon)
		local tab = { selected = false, hov = false, items = {}, sections = {}, name = name }
		local tabH = IsMobile and 32 or 30
		local btn = make("TextButton", { Size = udim2New(1, 0, 0, tabH), Text = "", AutoButtonColor = false, BorderSizePixel = 0, BackgroundTransparency = 1, LayoutOrder = #tabs + 1, ClipsDescendants = true, Parent = tabsFrame })
		bind(btn, "BackgroundColor3", "Element")
		round(btn, 5)
		local ind = make("Frame", { Size = udim2FromOffset(2, 0), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 2, 0.5, 0), BorderSizePixel = 0, ZIndex = 3, Parent = btn })
		pill(ind)
		bind(ind, "BackgroundColor3", "Accent")

		local x = 11
		local iconObj, iconIsImg, iconParts
		if icon ~= nil and icon ~= "" then
			local si = tostring(icon)
			if BuiltInIcons[si] then
				iconObj, iconParts = BuiltInIcons[si](btn)
				x = 30
			elseif si == "⚙" then
				iconObj, iconParts = BuiltInIcons.sliders(btn)
				x = 30
			elseif si == "★" then
				iconObj, iconParts = BuiltInIcons.credits(btn)
				x = 30
			else
				iconIsImg = typeof(icon) == "number" or si:match("^rbxasset") ~= nil or si:match("^%d+$") ~= nil
				if iconIsImg then
					iconObj = make("ImageLabel", { Size = udim2FromOffset(14, 14), Position = udim2New(0, 10, 0.5, -7), BackgroundTransparency = 1, Image = si:match("^%d+$") and ("rbxassetid://" .. si) or si, ZIndex = 2, Parent = btn })
				else
					iconObj = make("TextLabel", { Size = udim2FromOffset(14, 14), Position = udim2New(0, 10, 0.5, -7), BackgroundTransparency = 1, Text = si, Font = FONT_BOLD, TextSize = 11, ZIndex = 2, Parent = btn })
				end
				x = 30
			end
		end
		local lbl = make("TextLabel", { Size = udim2New(1, -(x + 6), 1, 0), Position = udim2FromOffset(x, 0), BackgroundTransparency = 1, Text = name, Font = FONT_MED, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd, ZIndex = 2, Parent = btn })

		local function paint(t)
			local s = tab.selected
			local txt = (s or tab.hov) and C("Text") or C("SubText")
			lbl.Font = s and FONT_BOLD or FONT_MED
			tween(btn, { BackgroundTransparency = s and 0.08 or (tab.hov and 0.52 or 1) }, t)
			tween(lbl, { TextColor3 = txt }, t)
			tween(ind, { Size = udim2FromOffset(2, s and 14 or 0) }, t == false and false or FAST)
			if iconParts then
				local icCol = s and C("Accent") or txt
				for i = 1, #iconParts do tween(iconParts[i], { BackgroundColor3 = icCol }, t) end
			elseif iconObj then
				if iconIsImg then tween(iconObj, { ImageColor3 = s and C("Accent") or C("SubText") }, t)
				else tween(iconObj, { TextColor3 = s and C("Accent") or txt }, t) end
			end
		end
		reg(paint)
		tab.paint = paint

		local page = make("ScrollingFrame", {
			Size = udim2FromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2,
			CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y, ScrollingDirection = Enum.ScrollingDirection.Y,
			Visible = false, Parent = pages,
		})
		bind(page, "ScrollBarImageColor3", "Stroke")
		make("UIPadding", { PaddingRight = UDim.new(0, 6), PaddingLeft = UDim.new(0, 1), PaddingTop = UDim.new(0, 1), PaddingBottom = UDim.new(0, 10), Parent = page })

		local left, right
		if IsMobile then
			local stack = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = page })
			make("UIListLayout", { Padding = UDim.new(0, 10), SortOrder = Enum.SortOrder.LayoutOrder, Parent = stack })
			left, right = stack, stack
		else
			local cols = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = page })
			make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, Padding = UDim.new(0, 12), VerticalAlignment = Enum.VerticalAlignment.Top, SortOrder = Enum.SortOrder.LayoutOrder, Parent = cols })
			local function column(order)
				local col = make("Frame", { Size = udim2New(0.5, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = order, Parent = cols })
				make("UIListLayout", { Padding = UDim.new(0, 10), SortOrder = Enum.SortOrder.LayoutOrder, Parent = col })
				return col
			end
			left, right = column(1), column(2)
		end

		tab.page = page
		tabs[#tabs + 1] = tab

		local function choose()
			if currentTab == tab then return end
			for i = 1, #tabs do
				local t = tabs[i]
				if t ~= tab and t.selected then
					t.selected = false
					t.page.Visible = false
					t.paint(FAST)
				end
			end
			tab.selected = true
			currentTab = tab
			page.Position = udim2FromOffset(0, 4)
			page.Visible = true
			tween(page, { Position = udim2FromOffset(0, 0) }, BACK)
			paint(FAST)
			applyFilter(tab)
		end
		tab.choose = choose
		btn.MouseButton1Click:Connect(function() ripple(btn); choose() end)
		btn.MouseEnter:Connect(function() tab.hov = true; paint() end)
		btn.MouseLeave:Connect(function() tab.hov = false; paint() end)
		if #tabs == 1 then choose() end

		function tab:AddSection(stitle, sideName)
			local parent = (sideName == "Right") and right or left
			local secWrap = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = nextOrder(parent), Parent = parent })
			make("UIListLayout", { Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder, Parent = secWrap })

			if stitle and stitle ~= "" then
				local hd = label(secWrap, stitle, { Font = FONT_BOLD, Size = 11, Role = "SubText", Box = udim2New(1, -4, 0, 15), Pos = udim2FromOffset(2, 0) })
				hd.LayoutOrder = 1
			end

			local frame = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BorderSizePixel = 0, LayoutOrder = 2, Parent = secWrap })
			bind(frame, "BackgroundColor3", "Surface")
			registerGlass(frame, 0.92)
			round(frame, 7)
			outline(frame, "Stroke", 1, 0.42)
			make("UIPadding", { PaddingTop = UDim.new(0, 7), PaddingBottom = UDim.new(0, 7), PaddingLeft = UDim.new(0, 7), PaddingRight = UDim.new(0, 7), Parent = frame })
			make("UIListLayout", { Padding = UDim.new(0, 4), SortOrder = Enum.SortOrder.LayoutOrder, Parent = frame })

			local secObj = setmetatable({ Frame = frame, Container = secWrap, Tab = tab, title = string.lower(stitle or "") }, Section)
			tab.sections[#tab.sections + 1] = secObj
			return secObj
		end
		return tab
	end

	function Window:SelectTab(name)
		for i = 1, #tabs do
			if tabs[i].name == name then tabs[i].choose(); return true end
		end
		return false
	end

	-- Minimal Floating Launcher
	local lSize = IsMobile and 46 or 40
	launcher = make("TextButton", {
		Name = "Launcher", Size = udim2FromOffset(lSize, lSize), Position = udim2New(0, 18, 0, 72), Text = letter, Font = FONT_BOLD,
		TextSize = floor(lSize * 0.42), AutoButtonColor = false, BorderSizePixel = 0, Visible = false, ZIndex = 5, Parent = gui,
	})
	bind(launcher, "BackgroundColor3", "Surface")
	bind(launcher, "TextColor3", "Text")
	round(launcher, 8)
	spinStroke(launcher, 1.2, 0.25)
	logoImage(launcher, cfg.Image, launcher, 8)
	launchScale = make("UIScale", { Parent = launcher })
	local lDrag = makeDraggable(launcher, launcher)
	launcher.MouseEnter:Connect(function() tween(launcher, { BackgroundColor3 = C("Hover") }, FAST) end)
	launcher.MouseLeave:Connect(function() tween(launcher, { BackgroundColor3 = C("Surface") }, FAST) end)
	launcher.Activated:Connect(function() if not lDrag.moved() and not visible then setVisible(true) end end)

	function Window:AddMobileButton() return { Set = function() end, Get = function() return false end } end
	function Window:SetMobileButtons() end
	function Window:SetMobileSize() end

	-- Clean Toast Notifications
	local toastW = IsMobile and 240 or 276
	local toasts = make("Frame", { Size = udim2New(0, toastW, 1, -28), AnchorPoint = Vector2.new(1, 0), Position = udim2New(1, -14, 0, 14), BackgroundTransparency = 1, ZIndex = 10, Parent = gui })
	make("UIListLayout", { Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder, VerticalAlignment = Enum.VerticalAlignment.Bottom, HorizontalAlignment = Enum.HorizontalAlignment.Right, Parent = toasts })

	function Window:Notify(ntitle, msg, dur, kind)
		if type(ntitle) == "table" then
			local t = ntitle
			ntitle, msg, dur, kind = t.Title, t.Content or t.Text, t.Duration, t.Type
		end
		ntitle = tostring(ntitle or "Notification")
		dur = tonumber(dur) or 3
		local col = KindColor[kind] or C("Accent")

		local slot = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, ClipsDescendants = false, LayoutOrder = nextOrder(toasts), Parent = toasts })
		local t = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, Position = udim2FromOffset(toastW + 20, 0), BorderSizePixel = 0, ClipsDescendants = true, Parent = slot })
		bind(t, "BackgroundColor3", "Surface")
		round(t, 6)
		outline(t, "Stroke", 1, 0.3)

		local dot = make("Frame", { Size = udim2FromOffset(6, 6), Position = udim2FromOffset(12, 13), BorderSizePixel = 0, BackgroundColor3 = col, Parent = t })
		pill(dot)

		local inner = make("Frame", { Size = udim2New(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, Parent = t })
		make("UIPadding", { PaddingTop = UDim.new(0, 9), PaddingBottom = UDim.new(0, 10), PaddingLeft = UDim.new(0, 25), PaddingRight = UDim.new(0, 12), Parent = inner })
		make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = inner })
		local tl = label(inner, ntitle, { Font = FONT_BOLD, Size = 12, Box = udim2New(1, 0, 0, 15) })
		tl.LayoutOrder = 1
		local ml = label(inner, msg or "", { Font = FONT_REG, Size = 11, Role = "SubText", Wrap = true, Box = udim2New(1, 0, 0, 0), Auto = Enum.AutomaticSize.Y })
		ml.LayoutOrder = 2
		local prog = make("Frame", { Size = udim2New(1, 0, 0, 1.5), Position = udim2New(0, 0, 1, -1.5), BorderSizePixel = 0, BackgroundColor3 = col, BackgroundTransparency = 0.25, Parent = t })
		local hitN = make("TextButton", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Text = "", ZIndex = 5, Parent = t })

		local gone = false
		local function dismiss()
			if gone or not slot.Parent then return end
			gone = true
			tween(t, { Position = udim2FromOffset(toastW + 24, 0) }, FAST)
			task.delay(0.14, function()
				if slot.Parent then slot:Destroy() end
			end)
		end
		hitN.MouseButton1Click:Connect(dismiss)
		tween(t, { Position = udim2FromOffset(0, 0) }, SPRING)
		tween(prog, { Size = udim2New(0, 0, 0, 1.5) }, TweenInfo.new(dur, Enum.EasingStyle.Linear))
		task.delay(dur, dismiss)
		return { Dismiss = dismiss }
	end

	local statLabel = make("TextLabel", { Size = udim2FromOffset(170, 22), Position = udim2New(1, -180, 0, 8), BackgroundTransparency = 1, Text = "", Font = FONT_MONO, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Right, Visible = false, ZIndex = 6, Parent = gui })
	bind(statLabel, "TextColor3", "SubText")

	-- Unified Window Heartbeat (idle-gated)
	local clock, rbAcc, fpsAcc, fpsFrames = 0, 0, 0, 0
	connect(RunService.Heartbeat, function(dt)
		clock += dt
		if statLabel.Visible then
			fpsAcc += dt
			fpsFrames += 1
			if fpsAcc >= 0.5 then
				local ok, p = pcall(function() return StatsService.Network.ServerStatsItem["Data Ping"]:GetValue() end)
				statLabel.Text = floor(fpsFrames / fpsAcc + 0.5) .. " FPS" .. (ok and (" · " .. floor(p) .. " ms") or "")
				fpsAcc, fpsFrames = 0, 0
			end
		end

		if L.border then
			local rot = clock * 52
			for i = #spinners, 1, -1 do
				local e = spinners[i]
				if e.g.Parent then e.g.Rotation = (rot + e.ofs) % 360 else table.remove(spinners, i) end
			end
		end

		if visible then
			if L.vBg and L.vBgAnim then vBackdrop.step(dt, clock) end
			if not transitioning then
				local moving = L.moveFade and isCharacterMoving()
				local targetFade = moving and clamp(L.moveFadeAmount, 0, 0.85) or 0
				if abs(targetFade - curMoveFade) > 0.002 then
					curMoveFade += (targetFade - curMoveFade) * min(1, dt * clamp(L.moveFadeSpeed or 10, 2, 24))
					applyMoveOpacity(curMoveFade)
				elseif curMoveFade ~= targetFade then
					curMoveFade = targetFade
					applyMoveOpacity(curMoveFade)
				end
			end
		end

		if L.rainbow then
			rbAcc += dt
			if rbAcc >= 0.06 then
				rbAcc = 0
				State.Accent = Color3.fromHSV((clock * 0.08 * L.rainbowSpeed) % 1, 0.65, 1)
				refreshAll(false)
			end
		end
	end)

	connect(UserInputService.InputBegan, function(i, processed)
		if State.Listening then return end
		if visible and i.KeyCode == Enum.KeyCode.Slash and not UserInputService:GetFocusedTextBox() then
			task.defer(function() if sBox.Parent then sBox:CaptureFocus() end end)
			return
		end
		if processed then return end
		if i.KeyCode == key then setVisible(not visible) end
	end)

	function Window:SetVisible(v) setVisible(v) end
	function Window:Toggle() setVisible(not visible) end
	function Window:IsVisible() return visible end
	function Window:Destroy() destroy() end
	function Window:SetKey(k) key = k end
	function Window:OnThemeChanged(fn) themeHooks[#themeHooks + 1] = fn end
	function Window:RefreshTheme(instant)
		refreshAll(instant and false or SLOW)
		vBackdrop.paint()
	end
	function Window:SetTheme(name)
		if Themes[name] then
			State.Theme = name
			L.theme = name
			refreshAll(SLOW)
			vBackdrop.paint()
			for i = 1, #themeHooks do pcall(themeHooks[i], name) end
			saveSoon()
		end
	end
	function Window:SetAccent(col)
		State.BaseAccent = col
		if not L.rainbow then State.Accent = col end
		L.customAccent = col ~= nil
		if col then L.accent = col:ToHex() end
		refreshAll(false)
		vBackdrop.paint()
		saveSoon()
	end
	function Window:SetRainbow(on)
		L.rainbow = on and true or false
		if not on then State.Accent = State.BaseAccent; refreshAll(SLOW); vBackdrop.paint() end
		saveSoon()
	end
	function Window:SetOpacity(x)
		State.Opacity = x
		L.opacity = x
		for i = #glassList, 1, -1 do
			local e = glassList[i]
			if e.f.Parent then
				e.f.BackgroundTransparency = clamp(1 - x * e.mult, 0, 0.94)
			else
				table.remove(glassList, i)
			end
		end
		if visible then applyMoveOpacity(curMoveFade) end
		saveSoon()
	end
	function Window:SetRounding(x)
		State.Rounding = x
		L.rounding = x
		for i = #corners, 1, -1 do
			local e = corners[i]
			if e.c.Parent then e.c.CornerRadius = UDim.new(0, floor(e.r * x + 0.5)) else table.remove(corners, i) end
		end
		saveSoon()
	end
	function Window:SetScale(x)
		State.Scale = x
		L.scale = x
		if visible then scaler.Scale = baseScale() end
		saveSoon()
	end
	function Window:SetBorder(on) L.border = on and true or false; refreshAll(false); saveSoon() end
	function Window:SetGlow(on)
		L.glow = on and true or false
		glowImg.Visible = L.glow
		if L.glow and visible then
			tween(glowImg, { ImageTransparency = clamp(0.86 + curMoveFade * 0.12, 0, 1) }, SLOW)
		end
		saveSoon()
	end
	function Window:SetBlur(on)
		L.blur = on and true or false
		blur.Enabled = L.blur and visible
		tween(blur, { Size = (visible and L.blur) and 10 or 0 }, SLOW)
		saveSoon()
	end
	function Window:SetRipple(on) L.ripple = on and true or false; saveSoon() end
	function Window:SetShimmer(on) L.shimmer = on and true or false; saveSoon() end
	function Window:SetMoveFade(on)
		L.moveFade = on and true or false
		if not on and visible and not transitioning then
			curMoveFade = 0
			applyMoveOpacity(0)
		end
		saveSoon()
	end
	function Window:SetMoveFadeAmount(x)
		L.moveFadeAmount = clamp(x, 0, 0.85)
		saveSoon()
	end
	function Window:SetVBackdrop(on, style, opacity, anim)
		if on ~= nil then L.vBg = on and true or false end
		if style ~= nil then L.vBgStyle = style end
		if opacity ~= nil then L.vBgOpacity = clamp(opacity, 0, 1) end
		if anim ~= nil then L.vBgAnim = anim and true or false end
		vBackdrop.rebuild()
		saveSoon()
	end
	function Window:SetLauncher(text, size)
		if text and text ~= "" then launcher.Text = text; logoText.Text = text end
		if size then launcher.Size = udim2FromOffset(size, size); launcher.TextSize = floor(size * 0.42) end
	end
	function Window:SetFPSCounter(on) statLabel.Visible = on end

	-- Instant snappy boot reveal (zero blocking splash wait unless cfg.Intro == true)
	local function openNow()
		if not alive or not visible then return end
		transitioning = true
		scaler.Scale = baseScale() * 0.96
		applyMoveOpacity(0)
		tween(scaler, { Scale = baseScale() }, SPRING)
		extras(true, SLOW)
		task.delay(0.18, function()
			if alive and visible then transitioning = false end
		end)
	end

	if cfg.Intro == true then
		holder.Visible = false
		local sp = make("Frame", { Size = udim2FromOffset(196, 72), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BorderSizePixel = 0, ZIndex = 20, Parent = gui })
		bind(sp, "BackgroundColor3", "Surface")
		round(sp, 8)
		outline(sp, "Stroke", 1, 0.3)
		local ss = make("UIScale", { Scale = 0.94, Parent = sp })
		logoTile(sp, 26, 6, letter, cfg.Image, udim2FromOffset(16, 23), 14)
		label(sp, title, { Font = FONT_BOLD, Size = 13, Box = udim2New(1, -56, 0, 16), Pos = udim2FromOffset(50, 20) })
		label(sp, "Initializing...", { Font = FONT_REG, Size = 11, Role = "SubText", Box = udim2New(1, -56, 0, 14), Pos = udim2FromOffset(50, 37) })
		tween(ss, { Scale = 1 }, SPRING)
		task.delay(0.28, function()
			if sp.Parent then sp:Destroy() end
			if alive then
				holder.Visible = true
				openNow()
			end
		end)
	else
		task.defer(openNow)
	end

	return Window
end

--------------------------------------------------------------------------------
-- FX Engine (lazy-allocated, pooled cursor/click effects)
--------------------------------------------------------------------------------
local fx = UI.fx
local FX = { parts = {}, bokehParts = {}, decoItems = {}, decoTicks = {}, alpha = 0 }
local Hud = {}
Lib.FX, Lib.Hud = FX, Hud

local function mix(a, b, t) return a + (b - a) * t end

local FXStyles = {
	["Versik Sovereign"] = {
		colors = { c(139, 92, 246), c(99, 102, 241), c(196, 181, 253), WHITE },
		size = { 2, 5 }, vx = { -0.01, 0.01 }, vy = { -0.045, -0.015 },
		sway = 0.018, glow = true, twinkle = true, shooting = true, count = 56, vig = c(16, 12, 34), deco = "versik",
	},
	["Plasma Vortex"] = {
		colors = { c(236, 72, 153), c(124, 92, 255), c(34, 211, 238), c(251, 191, 36) },
		size = { 3, 7 }, vx = { -0.018, 0.018 }, vy = { -0.018, 0.018 },
		sway = 0.032, wander = true, glow = true, twinkle = true, count = 60, vig = c(28, 8, 42), deco = "versik",
	},
	["Void Shards"] = {
		glyphs = { "◇", "◆", "✧" },
		textColors = { c(148, 162, 255), c(92, 224, 232), c(210, 215, 255) },
		size = { 9, 16 }, vx = { -0.008, 0.008 }, vy = { -0.05, -0.018 },
		sway = 0.015, spin = 36, twinkle = true, count = 46, vig = c(8, 10, 24), deco = "runes",
	},
	["Solar Flare"] = {
		colors = { c(255, 196, 56), c(255, 108, 36), c(255, 238, 160), c(255, 64, 48) },
		size = { 2, 6 }, vx = { 0.01, 0.04 }, vy = { -0.085, -0.028 },
		sway = 0.024, glow = true, twinkle = true, shooting = true, count = 60, vig = c(44, 16, 4), deco = "space",
	},
	["Bioluminescence"] = {
		colors = { c(45, 212, 191), c(56, 189, 248), c(167, 243, 208) },
		size = { 3, 7 }, vx = { -0.01, 0.01 }, vy = { -0.022, 0.014 },
		sway = 0.026, wander = true, glow = true, twinkle = true, count = 56, vig = c(4, 26, 32), deco = "ocean",
	},
	["Blood Eclipse"] = {
		colors = { c(244, 63, 94), c(190, 18, 60), c(251, 146, 60) },
		size = { 2, 7 }, vx = { -0.01, 0.01 }, vy = { -0.06, -0.02 },
		sway = 0.02, glow = true, twinkle = true, count = 58, vig = c(40, 6, 12), deco = "versik",
	},
	["Lightning Tempest"] = {
		colors = { c(147, 197, 253), c(219, 234, 254), c(129, 140, 248) },
		size = { 1, 2 }, stretch = 16, vx = { 0.025, 0.05 }, vy = { 0.6, 0.95 },
		sway = 0, count = 72, vig = c(8, 14, 40), deco = "storm",
	},
	["Christmas Eve"] = {
		colors = { WHITE, c(215, 240, 255), c(255, 232, 175) },
		size = { 2, 6 }, vx = { -0.014, 0.014 }, vy = { 0.03, 0.075 },
		sway = 0.018, glow = true, twinkle = true, shooting = true, count = 64, vig = c(10, 26, 20), deco = "aurora",
	},
	["Holiday Blizzard"] = { colors = { WHITE, c(205, 235, 255), c(240, 248, 255) }, size = { 2, 6 }, vx = { 0.05, 0.12 }, vy = { 0.08, 0.16 }, sway = 0.022, glow = true, count = 84, vig = c(14, 32, 52) },
	["North Pole Aurora"] = { colors = { c(110, 255, 195), c(120, 210, 255), c(255, 235, 165) }, size = { 2, 5 }, vx = { -0.01, 0.01 }, vy = { 0.018, 0.048 }, sway = 0.016, glow = true, twinkle = true, shooting = true, count = 60, vig = c(8, 30, 26), deco = "aurora" },
	["Silent Night Starlight"] = { colors = { c(255, 248, 215), c(195, 225, 255), c(255, 215, 125) }, size = { 2, 4 }, vx = { -0.005, 0.005 }, vy = { 0.012, 0.035 }, sway = 0.01, glow = true, twinkle = true, shooting = true, count = 56, vig = c(8, 14, 34), deco = "space" },
	["Arctic Diamond Dust"] = { colors = { WHITE, c(170, 238, 255), c(210, 248, 255) }, size = { 2, 4 }, vx = { -0.01, 0.01 }, vy = { 0.018, 0.048 }, sway = 0.014, glow = true, twinkle = true, count = 68, vig = c(10, 28, 46), deco = "aurora" },
	["Cozy Hearth Embers"] = { colors = { c(255, 148, 48), c(255, 92, 28), c(255, 216, 112) }, size = { 2, 5 }, vx = { -0.012, 0.012 }, vy = { -0.085, -0.03 }, sway = 0.024, glow = true, twinkle = true, count = 54, vig = c(44, 16, 6) },
	["Frost Snowfall"] = { colors = { WHITE, c(190, 225, 255) }, size = { 2, 5 }, vx = { -0.012, 0.012 }, vy = { 0.035, 0.085 }, sway = 0.015, glow = true, count = 64, vig = c(20, 42, 76) },
	["Celestial Stardust"] = { colors = { WHITE, c(170, 200, 255), c(255, 225, 150) }, size = { 2, 4 }, vx = { -0.004, 0.004 }, vy = { -0.012, -0.004 }, sway = 0.006, glow = true, twinkle = true, count = 58, vig = c(8, 12, 44), shooting = true },
	["Deep Space Nebula"] = { colors = { c(185, 120, 255), c(95, 175, 255), c(255, 115, 210), WHITE }, size = { 2, 5 }, vx = { -0.005, 0.005 }, vy = { -0.008, 0.008 }, sway = 0.008, wander = true, glow = true, twinkle = true, shooting = true, count = 62, vig = c(18, 8, 38), deco = "space" },
	["Golden Sparkles"] = { colors = { c(255, 218, 98), c(255, 244, 195), c(255, 176, 60) }, size = { 2, 5 }, vx = { -0.008, 0.008 }, vy = { -0.038, -0.012 }, sway = 0.016, glow = true, twinkle = true, count = 48, vig = c(36, 24, 6) },
	["Mystic Runes"] = { glyphs = { "ᚠ", "ᚢ", "ᚦ", "ᚨ", "ᚱ", "ᚲ", "ᚷ", "ᚹ", "ᛉ", "ᛞ" }, textColors = { c(175, 125, 255), c(110, 220, 255), c(235, 195, 255) }, size = { 11, 17 }, vx = { -0.006, 0.006 }, vy = { -0.045, -0.016 }, sway = 0.014, spin = 16, twinkle = true, flicker = true, count = 38, vig = c(24, 10, 46), deco = "runes" },
	["Cyber Grid Sparks"] = { colors = { c(0, 240, 255), c(255, 46, 151) }, size = { 1, 2.5 }, stretch = 10, vx = { 0, 0 }, vy = { 0.18, 0.38 }, sway = 0, count = 40, vig = c(40, 0, 52), deco = "cyber" },
	["Glitch Matrix"] = { glyphs = { "0", "1", "Ξ", "Δ", "Ø", "7", "9" }, textColors = { c(255, 46, 136), c(0, 240, 255), c(190, 255, 255) }, font = FONT_MONO, norot = true, flicker = true, size = { 10, 15 }, vx = { 0, 0 }, vy = { 0.16, 0.38 }, sway = 0, count = 52, vig = c(26, 4, 34), deco = "cyber" },
	["Toxic Fallout"] = { colors = { c(130, 255, 70), c(60, 220, 90), c(220, 255, 110) }, size = { 2, 6 }, vx = { -0.01, 0.01 }, vy = { -0.06, -0.02 }, sway = 0.02, glow = true, twinkle = true, count = 48, vig = c(8, 34, 12) },
	["Fireflies"] = { colors = { c(190, 255, 110), c(255, 240, 130) }, size = { 3, 5 }, vx = { -0.01, 0.01 }, vy = { -0.01, 0.01 }, sway = 0.03, glow = true, twinkle = true, wander = true, count = 32, vig = c(6, 28, 16) },
	["Rising Embers"] = { colors = { c(255, 120, 30), c(255, 70, 20), c(255, 190, 80) }, size = { 2, 5 }, vx = { -0.01, 0.01 }, vy = { -0.1, -0.035 }, sway = 0.022, glow = true, twinkle = true, count = 52, vig = c(52, 12, 0) },
	["Neon Rain"] = { colors = { c(80, 180, 255), c(150, 120, 255), c(0, 240, 255) }, size = { 1, 2 }, stretch = 15, vx = { 0.01, 0.02 }, vy = { 0.55, 0.88 }, sway = 0, count = 64, vig = c(6, 10, 42), deco = "storm" },
	["Ocean Bubbles"] = { colors = { c(170, 230, 255), c(120, 200, 255), c(200, 250, 255) }, size = { 4, 11 }, vx = { -0.004, 0.004 }, vy = { -0.065, -0.02 }, sway = 0.018, hollow = true, count = 36, vig = c(0, 28, 56), deco = "ocean" },
	["Matrix Code"] = { glyphs = { "0", "1", "ア", "カ", "サ", "タ", "ナ", "Z", "7" }, textColors = { c(0, 255, 120), c(120, 255, 170), c(0, 190, 90) }, font = FONT_MONO, norot = true, flicker = true, size = { 10, 15 }, vx = { 0, 0 }, vy = { 0.12, 0.3 }, sway = 0, count = 56, vig = c(0, 28, 10) },
	["Confetti Party"] = { colors = { c(255, 80, 120), c(255, 200, 60), c(80, 220, 140), c(80, 160, 255), c(190, 110, 255) }, size = { 4, 7 }, stretch = 1.7, vx = { -0.02, 0.02 }, vy = { 0.06, 0.12 }, sway = 0.026, spin = 190, count = 48 },
	["Aurora Sky"] = { colors = { WHITE, c(180, 255, 230), c(200, 180, 255) }, size = { 1.5, 3 }, vx = { -0.002, 0.002 }, vy = { -0.004, 0.004 }, sway = 0.004, twinkle = true, glow = true, count = 50, vig = c(4, 24, 30), deco = "aurora" },
}
table.clear(StyleNames)
for name in pairs(FXStyles) do StyleNames[#StyleNames + 1] = name end
table.sort(StyleNames)
StyleNames[#StyleNames + 1] = "None"
Lib.FXStyles = FXStyles

function FX.Set(k, v)
	fx[k] = v
	if k == "on" or k == "style" or k == "density" or k == "tint" or k == "deco" or k == "bokeh" then
		if FX.Rebuild then FX.Rebuild() end
	elseif k == "vignette" and FX.RefreshVignette then
		FX.RefreshVignette()
	end
	saveSoon()
end

function FX.Build(window)
	local gui = make("ScreenGui", { Name = "VersikFX", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 90, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	Registry.extra[#Registry.extra + 1] = gui
	local topGui = make("ScreenGui", { Name = "VersikFXTop", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 110, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	Registry.extra[#Registry.extra + 1] = topGui
	local root = make("Frame", { Name = "Root", Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ClipsDescendants = true, Visible = false, Parent = gui })
	local bokehLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ZIndex = 1, Parent = root })
	local partLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ZIndex = 2, Parent = root })
	local decoLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, ZIndex = 3, Parent = root })
	local topLayer = make("Frame", { Size = udim2FromScale(1, 1), BackgroundTransparency = 1, Parent = topGui })
	local holder = window.Gui:FindFirstChild("Holder")

	local function vp()
		local cam = workspace.CurrentCamera
		return cam and cam.ViewportSize or Vector2.new(1280, 720)
	end

	local edges = {}
	for _, d in ipairs({
		{ udim2New(1, 0, 0.30, 0), udim2New(0, 0, 0, 0), Vector2.new(0, 0), 90 },
		{ udim2New(1, 0, 0.30, 0), udim2New(0, 0, 1, 0), Vector2.new(0, 1), 270 },
		{ udim2New(0.20, 0, 1, 0), udim2New(0, 0, 0, 0), Vector2.new(0, 0), 0 },
		{ udim2New(0.20, 0, 1, 0), udim2New(1, 0, 0, 0), Vector2.new(1, 0), 180 },
	}) do
		local f = make("Frame", { Size = d[1], Position = d[2], AnchorPoint = d[3], BorderSizePixel = 0, BackgroundTransparency = 1, ZIndex = 1, Parent = root })
		make("UIGradient", { Rotation = d[4], Transparency = NumberSequence.new(0, 1), Parent = f })
		edges[#edges + 1] = f
	end
	function FX.RefreshVignette()
		local col
		if fx.tint == "Theme" or not (FX.style and FX.style.vig) then
			local a = C("Accent")
			col = Color3.new(a.R * 0.2, a.G * 0.2, a.B * 0.2)
		else
			col = FX.style.vig
		end
		for i = 1, 4 do edges[i].BackgroundColor3 = col end
	end

	local Deco = {}
	local function D(inst, prop, base)
		local it = { inst = inst, prop = prop, base = base }
		FX.decoItems[#FX.decoItems + 1] = it
		return it
	end
	local function disc(parent, d, pos, col, z)
		local f = make("Frame", { Size = udim2FromOffset(d, d), AnchorPoint = Vector2.new(0.5, 0.5), Position = pos, BackgroundColor3 = col, BorderSizePixel = 0, ZIndex = z or 3, Parent = parent })
		pill(f)
		return f
	end
	local function lightning(layer, tint)
		local flash = make("Frame", { Size = udim2FromScale(1, 1), BackgroundColor3 = tint or c(225, 220, 255), BackgroundTransparency = 1, BorderSizePixel = 0, ZIndex = 6, Parent = layer })
		local nextStrike = 6 + random() * 8
		FX.decoTicks[#FX.decoTicks + 1] = function(dt)
			if not fx.lightning then return end
			nextStrike -= dt
			if nextStrike > 0 then return end
			nextStrike = 7 + random() * 12
			local a = FX.alpha * fx.opacity
			if a < 0.1 then return end
			flash.BackgroundTransparency = 1 - 0.25 * a
			tween(flash, { BackgroundTransparency = 1 }, TweenInfo.new(0.35))
		end
	end

	function Deco.versik(layer)
		local V = vp()
		local u = clamp(V.Y / 720, 0.55, 1.3)
		local a1 = fx.tint == "Theme" and C("Accent") or c(139, 92, 246)
		local a2 = fx.tint == "Theme" and C("Accent2") or c(99, 102, 241)
		for i, cs in ipairs({
			{ x = 0.90, y = 0.85, sz = 110, swap = false },
			{ x = 0.10, y = 0.16, sz = 88,  swap = true },
		}) do
			local sz = floor(cs.sz * u)
			local pos = udim2FromScale(cs.x, cs.y)
			local vLbl = make("TextLabel", {
				Size = udim2FromOffset(sz, sz), AnchorPoint = Vector2.new(0.5, 0.5), Position = pos,
				BackgroundTransparency = 1, Text = "V", Font = FONT_BOLD, TextSize = floor(sz * 0.8),
				TextColor3 = WHITE, ZIndex = 4, Parent = layer,
			})
			local vg = make("UIGradient", { Rotation = 45, Color = cs.swap and ColorSequence.new(a2, a1) or ColorSequence.new(a1, a2), Parent = vLbl })
			D(vLbl, "TextTransparency", 0.78)
			FX.decoTicks[#FX.decoTicks + 1] = function(_, t)
				local sp = fx.speed
				vLbl.Position = udim2FromScale(cs.x + sin(t * 0.8 * sp + i) * 0.018, cs.y + cos(t * 1.0 * sp + i) * 0.022)
				vg.Rotation = (t * 24 * sp + i * 75) % 360
			end
		end
	end

	function Deco.cyber(layer)
		for i = 1, 10 do
			D(make("Frame", { Size = udim2New(1, 0, 0, 1), Position = udim2FromScale(0, i / 11), BackgroundColor3 = c(0, 240, 255), BorderSizePixel = 0, ZIndex = 3, Parent = layer }), "BackgroundTransparency", 0.94)
		end
		for i = 1, 16 do
			D(make("Frame", { Size = udim2New(0, 1, 1, 0), Position = udim2FromScale(i / 17, 0), BackgroundColor3 = c(255, 46, 151), BorderSizePixel = 0, ZIndex = 3, Parent = layer }), "BackgroundTransparency", 0.96)
		end
	end

	function Deco.aurora(layer)
		local cols = { { c(52, 211, 153), c(56, 189, 248) }, { c(139, 92, 246), c(45, 212, 191) } }
		for i = 1, 2 do
			local band = make("Frame", { Size = udim2New(1.5, 0, 0.28, 0), AnchorPoint = Vector2.new(0.5, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0, ZIndex = 3, Parent = layer })
			make("UIGradient", { Color = ColorSequence.new(cols[i][1], cols[i][2]), Transparency = NumberSequence.new({ kp(0, 1), kp(0.5, 0.35), kp(1, 1) }), Rotation = 90, Parent = band })
			D(band, "BackgroundTransparency", 0.84)
			FX.decoTicks[#FX.decoTicks + 1] = function(_, t)
				band.Position = udim2FromScale(0.5 + 0.1 * sin(t * 0.07 * fx.speed + i * 2), 0.15 + i * 0.07)
				band.Rotation = -6 + 4 * sin(t * 0.09 * fx.speed + i)
			end
		end
	end

	function Deco.ocean(layer)
		local floorF = make("Frame", { Size = udim2New(1, 0, 0.28, 0), AnchorPoint = Vector2.new(0, 1), Position = udim2FromScale(0, 1), BackgroundColor3 = c(0, 56, 104), BorderSizePixel = 0, ZIndex = 3, Parent = layer })
		make("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(1, 0), Parent = floorF })
		D(floorF, "BackgroundTransparency", 0.65)
	end

	function Deco.storm(layer)
		local fog = make("Frame", { Size = udim2New(1, 0, 0.36, 0), BackgroundColor3 = c(24, 32, 72), BorderSizePixel = 0, ZIndex = 3, Parent = layer })
		make("UIGradient", { Rotation = 90, Transparency = NumberSequence.new(0, 1), Parent = fog })
		D(fog, "BackgroundTransparency", 0.6)
		lightning(layer, c(200, 220, 255))
	end

	function Deco.space(layer)
		local V = vp()
		local u = clamp(V.Y / 720, 0.55, 1.25)
		for _, n in ipairs({
			{ c(139, 92, 246), udim2FromScale(0.24, 0.30), 360 },
			{ c(59, 130, 246), udim2FromScale(0.76, 0.68), 390 },
		}) do
			D(disc(layer, n[3] * u, n[2], n[1], 3), "BackgroundTransparency", 0.93)
		end
	end

	function Deco.runes(layer)
		local V = vp()
		local u = clamp(V.Y / 720, 0.55, 1.25)
		for i, r in ipairs({ 220, 160 }) do
			local ring = make("Frame", { Size = udim2FromOffset(r * u, r * u), AnchorPoint = Vector2.new(0.5, 0.5), Position = udim2FromScale(0.5, 0.5), BackgroundTransparency = 1, ZIndex = 3, Parent = layer })
			pill(ring)
			local st = make("UIStroke", { Thickness = 1, Color = i == 1 and c(167, 139, 250) or c(56, 189, 248), Parent = ring })
			D(st, "Transparency", 0.85)
		end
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
		p.fq = 0.6 + random() * 1.6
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
			local col = fx.tint == "Theme" and ((random() < 0.6) and C("Accent") or C("Accent2")) or st.colors[random(#st.colors)]
			p.f.BackgroundColor3 = col
			if p.g then p.g.Color = col end
		end
	end

	local function rebuild()
		for i = 1, #FX.parts do FX.parts[i].f:Destroy() end
		table.clear(FX.parts)
		bokehLayer:ClearAllChildren()
		table.clear(FX.bokehParts)
		decoLayer:ClearAllChildren()
		table.clear(FX.decoItems)
		table.clear(FX.decoTicks)

		if not fx.on then
			FX.style = nil
			root.Visible = false
			return
		end

		local st = FXStyles[fx.style]
		FX.style = st
		FX.RefreshVignette()
		if not st then return end

		if fx.bokeh then
			local bCount = IsMobile and 4 or 7
			for i = 1, bCount do
				local d = random(90, 190)
				local col = (fx.tint == "Theme" or not st.colors) and ((i % 2 == 0) and C("Accent") or C("Accent2")) or st.colors[(i - 1) % #st.colors + 1]
				FX.bokehParts[i] = {
					f = disc(bokehLayer, d, udim2FromScale(random(), random()), col, 1),
					x = random(), y = random(),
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

	-- Pooled top-layer particles (zero GC allocations during cursor movement/clicks)
	local dotPool, poolIdx, POOL_MAX = {}, 0, 28
	local function emitDot(pos, size, col, life, to)
		poolIdx = (poolIdx % POOL_MAX) + 1
		local d = dotPool[poolIdx]
		if not d or not d.Parent then
			d = make("Frame", { AnchorPoint = Vector2.new(0.5, 0.5), BorderSizePixel = 0, Visible = false, Parent = topLayer })
			pill(d)
			dotPool[poolIdx] = d
		end
		d.Visible = true
		d.Size = udim2FromOffset(size, size)
		d.Position = udim2FromOffset(pos.X, pos.Y)
		d.BackgroundColor3 = col
		d.BackgroundTransparency = 0.2
		tween(d, { Position = to and udim2FromOffset(to.X, to.Y) or d.Position, Size = udim2FromOffset(0, 0), BackgroundTransparency = 1 }, TweenInfo.new(life, Enum.EasingStyle.Quart, Enum.EasingDirection.Out))
	end

	local function burst(pos)
		for i = 1, 8 do
			local ang = (i / 8) * math.pi * 2 + random() * 0.3
			local dist = 16 + random() * 18
			emitDot(pos, random(3, 5), (i % 2 == 0) and C("Accent") or C("Accent2"), 0.34, pos + Vector2.new(cos(ang) * dist, sin(ang) * dist))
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

	local function shoot(A)
		local x0, y0 = 0.05 + random() * 0.6, random() * 0.35
		local s = make("Frame", {
			Size = udim2FromOffset(random(70, 130), 1.5), AnchorPoint = Vector2.new(1, 0.5), Position = udim2FromScale(x0, y0),
			Rotation = 28, BorderSizePixel = 0, BackgroundColor3 = fx.tint == "Theme" and C("Accent") or WHITE,
			BackgroundTransparency = 1 - 0.85 * fx.opacity * A, ZIndex = 2, Parent = partLayer,
		})
		make("UIGradient", { Transparency = NumberSequence.new(1, 0), Parent = s })
		tween(s, { Position = udim2FromScale(x0 + 0.3, y0 + 0.16), BackgroundTransparency = 1 }, TweenInfo.new(0.8, Enum.EasingStyle.Quad, Enum.EasingDirection.In))
		task.delay(0.85, function() s:Destroy() end)
	end

	local clock, A, nextShoot = 0, 0, 2.5
	local lastM, trailAcc, trailFlip = nil, 0, false
	connect(RunService.Heartbeat, function(dt)
		local open = holder and holder.Visible
		if fx.trail and open then
			trailAcc += dt
			if trailAcc >= 0.02 then
				local m = UserInputService:GetMouseLocation()
				if not lastM or (m - lastM).Magnitude > 4 then
					trailAcc = 0
					lastM = m
					trailFlip = not trailFlip
					emitDot(m, 5, trailFlip and C("Accent") or C("Accent2"), 0.32)
				end
			end
		end

		local want = fx.on and (open or not fx.menuOnly) and FX.style ~= nil
		local targetA = want and 1 or 0
		if A == 0 and targetA == 0 then return end

		clock += dt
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

		local dtSpd = dt * fx.speed
		local baseAlpha = fx.opacity * A

		for i = 1, #FX.bokehParts do
			local bp = FX.bokehParts[i]
			bp.x = (bp.x + bp.vx * dtSpd) % 1
			bp.y = (bp.y + bp.vy * dtSpd) % 1
			bp.f.Position = udim2FromScale(bp.x, bp.y)
			bp.f.BackgroundTransparency = clamp(1 - (0.04 + 0.025 * sin(clock * 0.7 + bp.ph)) * baseAlpha, 0.88, 1)
		end

		local V = vp()
		local mLoc = fx.interactive and UserInputService:GetMouseLocation() or nil
		local mx, my = mLoc and (mLoc.X / max(1, V.X)) or -9, mLoc and (mLoc.Y / max(1, V.Y)) or -9

		local stSway, stSpin, stTwinkle, stWander, stFlicker, stHollow, glyphs, parts =
			st.sway, st.spin, st.twinkle, st.wander, st.flicker, st.hollow, st.glyphs, FX.parts

		for i = 1, #parts do
			local p = parts[i]
			local z = p.z
			local phase = clock * p.fq + p.ph
			local sPhase = sin(phase)
			local x = p.x + (p.vx * z + sPhase * stSway) * dtSpd
			local y = p.y + (p.vy * z + (stWander and cos(phase * 0.8) * stSway or 0)) * dtSpd

			if fx.interactive and not st.stretch then
				local dx, dy = x - mx, y - my
				local d2 = dx * dx + dy * dy
				if d2 < 0.012 and d2 > 0.00001 then
					local d = sqrt(d2)
					local inv = (0.11 - d) * dt * 1.3 / d
					x += dx * inv
					y += dy * inv
				end
			end

			if x > 1.08 or x < -0.08 or y > 1.08 or y < -0.08 then
				spawn(p, false)
			else
				p.x, p.y = x, y
				p.f.Position = udim2FromScale(x, y)
			end
			if stSpin then p.f.Rotation += stSpin * dtSpd * z end
			local tw = stTwinkle and (0.3 + 0.7 * abs(sPhase)) or 1
			local a = baseAlpha * tw * (0.4 + 0.6 * z)
			if p.isGlyph then
				p.f.TextTransparency = 1 - a
				if stFlicker and random() < 0.025 then p.f.Text = glyphs[random(#glyphs)] end
			elseif stHollow then
				p.f.BackgroundTransparency = 1 - a * 0.15
				if p.g then p.g.Transparency = 1 - a * 0.9 end
			else
				p.f.BackgroundTransparency = 1 - a
				if p.g then p.g.Transparency = 1 - a * 0.55 end
			end
		end

		if st.shooting then
			nextShoot -= dt
			if nextShoot <= 0 then nextShoot = 3 + random() * 4; shoot(A) end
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
		if fx.on then
			FX.RefreshVignette()
			if fx.tint == "Theme" then rebuild() end
		end
	end)
	if fx.on then task.defer(rebuild) end

	window.SetAmbienceEnabled = function(_, on) FX.Set("on", on) end
	window.SetAmbienceStyle = function(_, n) FX.Set("style", n) end
	window.SetAmbienceOpacity = function(_, x) FX.Set("opacity", x) end
end

--------------------------------------------------------------------------------
-- HUD: clean telemetry pill + minimal keybind list
--------------------------------------------------------------------------------
local KeyShort = {
	LeftShift = "LShift", RightShift = "RShift", LeftControl = "LCtrl", RightControl = "RCtrl", LeftAlt = "LAlt", RightAlt = "RAlt",
	Backspace = "Bksp", Return = "Enter", CapsLock = "Caps", One = "1", Two = "2", Three = "3", Four = "4", Five = "5", Six = "6",
	Seven = "7", Eight = "8", Nine = "9", Zero = "0", Backquote = "`", Minus = "-", Equals = "=", LeftBracket = "[", RightBracket = "]",
	Semicolon = ";", Quote = "'", Comma = ",", Period = ".", Slash = "/", BackSlash = "\\",
}
local function keyText(k) return k and (KeyShort[k.Name] or k.Name) or "None" end

local Presets = {
	["Top Center"] = { Vector2.new(0.5, 0), udim2New(0.5, 0, 0, 10) },
	["Top Left"] = { Vector2.new(0, 0), udim2New(0, 12, 0, 10) },
	["Top Right"] = { Vector2.new(1, 0), udim2New(1, -12, 0, 10) },
	["Bottom Center"] = { Vector2.new(0.5, 1), udim2New(0.5, 0, 1, -10) },
}
Lib.StatsPresets = { "Top Center", "Top Left", "Top Right", "Bottom Center" }

function Hud.Build(window, cfg)
	cfg = cfg or {}
	if cfg.Image == nil or cfg.Image == "" then cfg.Image = LOGO_URL end
	local S, K = UI.stats, UI.keys
	local gui = make("ScreenGui", { Name = "VersikHUD", ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 95, ZIndexBehavior = Enum.ZIndexBehavior.Sibling, Parent = PlayerGui })
	Registry.extra[#Registry.extra + 1] = gui
	local GOOD, WARN, BAD = c(52, 211, 153), c(245, 158, 11), c(239, 68, 68)

	-- Clean Minimal Telemetry Bar
	local bar = make("Frame", { Name = "Stats", AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 26), AnchorPoint = Vector2.new(1, 0), Position = udim2New(1, -12, 0, 10), BorderSizePixel = 0, ZIndex = 2, Parent = gui })
	bind(bar, "BackgroundColor3", "Surface")
	round(bar, 6)
	spinStroke(bar, 1.15, 0.3)
	local barScale = make("UIScale", { Parent = bar })
	make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, VerticalAlignment = Enum.VerticalAlignment.Center, Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder, Parent = bar })
	make("UIPadding", { PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 9), Parent = bar })

	local segs = {}
	local function seg(id, order)
		local f = make("Frame", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 26), BackgroundTransparency = 1, LayoutOrder = order, Parent = bar })
		make("UIListLayout", { FillDirection = Enum.FillDirection.Horizontal, VerticalAlignment = Enum.VerticalAlignment.Center, Padding = UDim.new(0, 5), SortOrder = Enum.SortOrder.LayoutOrder, Parent = f })
		local sep = make("Frame", { Size = udim2FromOffset(1, 11), BorderSizePixel = 0, BackgroundTransparency = 0.45, LayoutOrder = 0, Parent = f })
		bind(sep, "BackgroundColor3", "Stroke")
		segs[id] = { f = f, sep = sep }
		return f
	end
	local function txt(parent, text, order, mono, role)
		local l = make("TextLabel", { AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 14), BackgroundTransparency = 1, Text = text, Font = mono and FONT_MONO or FONT_MED, TextSize = 11, LayoutOrder = order, Parent = parent })
		bind(l, "TextColor3", role)
		return l
	end

	local sId = seg("id", 1)
	segs.id.sep.Visible = false
	local logo = logoTile(sId, 16, 4, cfg.Letter or "V", cfg.Image, nil, 9)
	logo.LayoutOrder = 1
	local nameL = txt(sId, LocalPlayer.DisplayName, 2, false, "Text")

	local sFps = seg("fps", 2)
	local fpsDot = make("Frame", { Size = udim2FromOffset(5, 5), BorderSizePixel = 0, BackgroundColor3 = GOOD, LayoutOrder = 1, Parent = sFps })
	pill(fpsDot)
	local fpsV = txt(sFps, "--", 2, true, "Text")
	txt(sFps, "FPS", 3, false, "SubText")

	local sPing = seg("ping", 3)
	local pingDot = make("Frame", { Size = udim2FromOffset(5, 5), BorderSizePixel = 0, BackgroundColor3 = GOOD, LayoutOrder = 1, Parent = sPing })
	pill(pingDot)
	local pingV = txt(sPing, "--", 2, true, "Text")
	txt(sPing, "ms", 3, false, "SubText")

	local sPl = seg("players", 4)
	local plV = txt(sPl, "--", 1, true, "Text")
	txt(sPl, "online", 2, false, "SubText")

	local sTime = seg("time", 5)
	local timeV = txt(sTime, "--:--", 1, true, "SubText")

	local ORDER = { "id", "fps", "ping", "players", "time" }
	local function applyStats()
		logo.Visible, nameL.Visible = S.logo, S.name
		local vis = { id = S.logo or S.name, fps = S.fps, ping = S.ping, players = S.players, time = S.time }
		local first = true
		for i = 1, #ORDER do
			local id = ORDER[i]
			local sg = segs[id]
			sg.f.Visible = vis[id]
			if id ~= "id" then sg.sep.Visible = vis[id] and not first end
			if vis[id] then first = false end
		end
		bar.Visible = S.on
		bar.BackgroundTransparency = clamp(1 - S.opacity, 0, 0.94)
		barScale.Scale = S.scale
	end
	local function placeStats(instant)
		local p = Presets[S.preset] or Presets["Top Right"]
		bar.AnchorPoint = p[1]
		tween(bar, { Position = p[2] }, instant and false or BACK)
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
		if S.fps then
			fpsV.Text = tostring(f)
			fpsDot.BackgroundColor3 = S.quality and (f >= 55 and GOOD or (f >= 30 and WARN or BAD)) or C("Accent")
		end
		if S.ping then
			local ok, p = pcall(function() return StatsService.Network.ServerStatsItem["Data Ping"]:GetValue() end)
			local ping = ok and floor(p) or 0
			pingV.Text = ok and tostring(ping) or "--"
			pingDot.BackgroundColor3 = S.quality and (ping <= 100 and GOOD or (ping <= 200 and WARN or BAD)) or C("Accent")
		end
		if S.players then plV.Text = tostring(#Players:GetPlayers()) end
		if S.time then timeV.Text = os.date("%H:%M") end
	end)

	-- Clean Minimal Keybind Panel
	local panel = make("Frame", { Name = "Keybinds", Size = udim2FromOffset(196, 30), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 14, 0.5, 0), BorderSizePixel = 0, ClipsDescendants = true, ZIndex = 2, Parent = gui })
	bind(panel, "BackgroundColor3", "Surface")
	round(panel, 6)
	spinStroke(panel, 1.15, 0.3)
	local panelScale = make("UIScale", { Parent = panel })

	local header = make("Frame", { Size = udim2New(1, 0, 0, 28), BackgroundTransparency = 1, Parent = panel })
	label(header, "Keybinds", { Font = FONT_BOLD, Size = 11, Role = "Text", Box = udim2New(1, -48, 1, 0), Pos = udim2FromOffset(10, 0) })
	local badge = make("TextButton", { Size = udim2FromOffset(22, 16), Position = udim2New(1, -28, 0, 6), Text = "0", Font = FONT_MONO, TextSize = 10, AutoButtonColor = false, BorderSizePixel = 0, Parent = header })
	bind(badge, "BackgroundColor3", "Element")
	bind(badge, "TextColor3", "SubText")
	round(badge, 4)
	outline(badge, "Stroke", 1, 0.55)
	local divider = make("Frame", { Size = udim2New(1, 0, 0, 1), Position = udim2FromOffset(0, 28), BorderSizePixel = 0, BackgroundTransparency = 0.45, Parent = panel })
	bind(divider, "BackgroundColor3", "Stroke")
	makeDraggable(header, panel)

	local list = make("ScrollingFrame", { Size = udim2New(1, -10, 0, 0), Position = udim2FromOffset(5, 33), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 2, CanvasSize = udim2New(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Parent = panel })
	bind(list, "ScrollBarImageColor3", "Stroke")
	make("UIListLayout", { Padding = UDim.new(0, 2), SortOrder = Enum.SortOrder.LayoutOrder, Parent = list })

	local rows = {}
	local function relayout()
		local shown = 0
		for i = 1, #rows do
			local r = rows[i]
			local vis = r.kind == "ui" or K.showUnbound or (r.h and r.h.key ~= nil)
			r.f.Visible = vis
			if vis then shown += 1 end
		end
		badge.Text = tostring(shown)
		local h = min(shown, K.maxRows) * 24
		list.Visible = not K.collapsed and shown > 0
		divider.Visible = not K.collapsed and shown > 0
		list.Size = udim2New(1, -10, 0, h)
		tween(panel, { Size = udim2FromOffset(196, (K.collapsed or shown == 0) and 28 or (37 + h)) }, BACK)
		panel.Visible = K.on
		panel.BackgroundTransparency = clamp(1 - K.opacity, 0, 0.94)
		panelScale.Scale = K.scale
	end
	badge.MouseButton1Click:Connect(function() K.collapsed = not K.collapsed; relayout(); saveSoon() end)

	local function listenKey(b, o)
		if State.Listening then return end
		State.Listening = true
		b.Text = "..."
		local con
		local function stop()
			if con.Connected then con:Disconnect() end
			task.defer(function() State.Listening = false end)
			b.Text = keyText(o.getKey())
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
		task.delay(8, function() if con.Connected then stop() end end)
	end

	local function addRow(o)
		local f = make("Frame", { Size = udim2New(1, 0, 0, 22), BorderSizePixel = 0, BackgroundTransparency = 1, LayoutOrder = #rows + 1, Parent = list })
		round(f, 4)

		local stateDot
		local xLeft = 6
		if o.kind == "toggle" then
			stateDot = make("Frame", { Size = udim2FromOffset(5, 5), AnchorPoint = Vector2.new(0, 0.5), Position = udim2New(0, 6, 0.5, 0), BorderSizePixel = 0, Parent = f })
			pill(stateDot)
			xLeft = 16
		end

		local lb = label(f, o.name, { Size = 11, Role = "SubText", Box = udim2New(1, -(xLeft + 58), 1, 0), Pos = udim2FromOffset(xLeft, 0), Truncate = true })
		local rowHit = make("TextButton", { Size = udim2New(1, -56, 1, 0), BackgroundTransparency = 1, Text = "", ZIndex = 2, Parent = f })
		rowHit.MouseButton1Click:Connect(function()
			if o.kind == "toggle" and o.h and o.h.Set then o.h.Set(not o.h.state)
			elseif o.run then o.run() end
		end)

		local kb = make("TextButton", {
			AutomaticSize = Enum.AutomaticSize.X, Size = udim2FromOffset(0, 17), AnchorPoint = Vector2.new(1, 0.5), Position = udim2New(1, -4, 0.5, 0),
			Text = keyText(o.getKey()), Font = FONT_MONO, TextSize = 9, AutoButtonColor = false, BorderSizePixel = 0, ZIndex = 3, Parent = f,
		})
		bind(kb, "BackgroundColor3", "Element")
		bind(kb, "TextColor3", "SubText")
		round(kb, 3)
		outline(kb, "Stroke", 1, 0.55)
		make("UIPadding", { PaddingLeft = UDim.new(0, 5), PaddingRight = UDim.new(0, 5), Parent = kb })
		make("UISizeConstraint", { MinSize = Vector2.new(26, 17), Parent = kb })
		kb.MouseButton1Click:Connect(function() listenKey(kb, o) end)

		local row = { f = f, kind = o.kind, h = o.h }
		if stateDot then
			local on = false
			local function paintState(t)
				tween(stateDot, { BackgroundColor3 = on and C("Accent") or C("Stroke") }, t)
				tween(lb, { TextColor3 = on and C("Text") or C("SubText") }, t)
			end
			reg(paintState)
			row.setOn = function(v)
				on = v and true or false
				paintState(FAST)
			end
		end
		row.refresh = function() kb.Text = keyText(o.getKey()) end
		rows[#rows + 1] = row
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
	uiRow = addRow({ name = "Toggle Menu", kind = "ui", getKey = function() return winKey end, setKey = setMenuKey, run = function() window:Toggle() end })

	function Hud.addFeature(h)
		local def = h.Def
		local isBtn = def.Kind == "button"
		local row
		row = addRow({
			name = def.Name, kind = isBtn and "button" or "toggle", h = h,
			getKey = function() return h.key end,
			setKey = function(k)
				if k then
					for i = 1, #rows do
						local r = rows[i]
						if r.h and r.h ~= h and r.h.key == k then r.h.key = nil; r.refresh() end
					end
				end
				h.key = k
				row.refresh()
				relayout()
				saveSoon()
			end,
			run = function() if h.Run then h.Run() end end,
		})
		if row.setOn then row.setOn(h.state); h.sync[#h.sync + 1] = row.setOn end
		relayout()
	end

	connect(UserInputService.InputBegan, function(i, processed)
		if processed or State.Listening or i.UserInputType ~= Enum.UserInputType.Keyboard then return end
		for _, h in pairs(Registry.built) do
			if h.key and h.key == i.KeyCode then
				if h.Run then h.Run() elseif h.Set then h.Set(not h.state) end
			end
		end
	end)

	function Hud.SetStat(k, v) S[k] = v; if k == "preset" then placeStats() end; applyStats(); saveSoon() end
	function Hud.SetKeys(k, v) K[k] = v; relayout(); saveSoon() end
	function Hud.ResetStats() placeStats() end
	function Hud.ResetKeys() tween(panel, { Position = udim2New(0, 14, 0.5, 0) }, BACK) end

	applyStats()
	placeStats(true)
	relayout()
end

--------------------------------------------------------------------------------
-- DISCORD & CREDITS TAB (clean layout)
--------------------------------------------------------------------------------
local function joinDiscord(Window)
	local req = (syn and syn.request) or http_request or request
	if not IsMobile and req then
		task.spawn(pcall, req, {
			Url = "http://127.0.0.1:6463/rpc?v=1",
			Method = "POST",
			Headers = { ["Content-Type"] = "application/json", ["Origin"] = "https://discord.com" },
			Body = HttpService:JSONEncode({ cmd = "INVITE_BROWSER", args = { code = DISCORD_CODE }, nonce = HttpService:GenerateGUID(false) }),
		})
	end
	local copy = setclipboard or toclipboard or (Clipboard and Clipboard.set)
	if typeof(copy) == "function" then
		pcall(copy, DISCORD_URL)
		if Window then Window:Notify("Discord", "Copied invite: " .. DISCORD_URL, 3.5, "Success") end
	else
		if Window then Window:Notify("Discord", DISCORD_URL, 4, "Info") end
	end
end

function Lib:BuildDiscord()
	local Window = Registry.window
	if not Window or Registry._discordBuilt then return end
	Registry._discordBuilt = true

	local tab = Window:AddTab("Credits", "credits")
	local discSec = tab:AddSection("Community", "Left")

	local banner = make("Frame", { Size = udim2New(1, 0, 0, 92), BorderSizePixel = 0, LayoutOrder = nextOrder(discSec.Frame), Parent = discSec.Frame })
	bind(banner, "BackgroundColor3", "Element")
	round(banner, 6)
	outline(banner, "Stroke", 1, 0.45)

	logoTile(banner, 32, 6, "V", LOGO_URL, udim2FromOffset(12, 11), 15)
	label(banner, "Versik Community", { Font = FONT_BOLD, Size = 12, Box = udim2New(1, -60, 0, 16), Pos = udim2FromOffset(52, 11) })
	label(banner, "Changelogs, script support, and announcements", { Font = FONT_REG, Size = 11, Role = "SubText", Box = udim2New(1, -60, 0, 14), Pos = udim2FromOffset(52, 27), Truncate = true })

	local joinBtn = make("TextButton", {
		Size = udim2New(1, -24, 0, 28), Position = udim2FromOffset(12, 53),
		BackgroundColor3 = c(88, 101, 242), Text = "Join Discord  ·  discord.gg/" .. DISCORD_CODE,
		Font = FONT_MED, TextSize = 11, TextColor3 = WHITE, AutoButtonColor = false, BorderSizePixel = 0, Parent = banner,
	})
	round(joinBtn, 5)
	joinBtn.MouseEnter:Connect(function() tween(joinBtn, { BackgroundColor3 = c(102, 115, 250) }, FAST) end)
	joinBtn.MouseLeave:Connect(function() tween(joinBtn, { BackgroundColor3 = c(88, 101, 242) }, FAST) end)
	joinBtn.MouseButton1Click:Connect(function() ripple(banner); joinDiscord(Window) end)
	indexItem(discSec, banner, "discord server join " .. DISCORD_URL)

	discSec:AddButton({ Name = "Copy Invite URL", Desc = DISCORD_URL, Callback = function() joinDiscord(Window) end })

	local leadSec = tab:AddSection("Core Team", "Left")
	leadSec:AddProfile({ Username = CREDITS_DATA.Founder.Name, Role = CREDITS_DATA.Founder.Role, Badge = CREDITS_DATA.Founder.Badge, Color = CREDITS_DATA.Founder.Color })
	leadSec:AddProfile({ Username = CREDITS_DATA.CoFounder.Name, Role = CREDITS_DATA.CoFounder.Role, Badge = CREDITS_DATA.CoFounder.Badge, Color = CREDITS_DATA.CoFounder.Color })

	local testSec = tab:AddSection("Quality Assurance", "Right")
	for i = 1, #CREDITS_DATA.Testers do
		local tester = CREDITS_DATA.Testers[i]
		testSec:AddProfile({ Username = tester.Name, Role = tester.Role, Badge = tester.Badge, Color = tester.Color })
	end

	local infoSec = tab:AddSection("Build Info", "Right")
	infoSec:AddCard({
		Title = "Versik Core  ·  v" .. Lib.Version,
		Body = ("Platform: %s\nSelect any team member card to copy their Discord handle."):format(IsMobile and "Mobile (Touch)" or "Desktop (Keyboard & Mouse)"),
	})
end

--------------------------------------------------------------------------------
-- CUSTOM THEME STUDIO BUILDER
--------------------------------------------------------------------------------
local function buildThemeStudio(lookTab, Window, themeDD)
	local studio = lookTab:AddSection("Theme Studio", "Right")
	studio:AddLabel("Customize UI surface tokens, save custom presets, or share JSON theme codes.")

	local draftName = "Custom Theme"
	local draft = {}
	local pickers = {}

	local function loadIntoDraft(srcTheme)
		local src = srcTheme or Themes[State.Theme] or Themes.Versik
		for i = 1, #THEME_ROLES do
			local role = THEME_ROLES[i]
			draft[role] = src[role] or Themes.Versik[role]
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
			State.Accent = nil
			State.BaseAccent = nil
			UI.look.customAccent = false
		end
		Window:RefreshTheme(true)
	end

	local nameBox = studio:AddTextbox({
		Name = "Preset Name", Default = draftName, Placeholder = "Custom Theme", MaxLength = 24,
		Callback = function(t) draftName = (t ~= "" and t) or "Custom Theme" end,
	})

	studio:AddToggle({
		Name = "Live Preview", Desc = "Apply color changes immediately while editing",
		Default = true, Callback = function(v) livePreview = v end,
	})

	local roleLabels = {
		Background = "Window Background",
		Surface    = "Sidebar & Section Surface",
		Element    = "Control Surface",
		Hover      = "Control Hover",
		Stroke     = "Hairline Borders",
		Accent     = "Primary Accent",
		Accent2    = "Secondary Accent",
		Text       = "Primary Text",
		SubText    = "Muted Text",
	}

	for i = 1, #THEME_ROLES do
		local role = THEME_ROLES[i]
		pickers[role] = studio:AddColorPicker({
			Name = roleLabels[role] or role,
			Default = draft[role],
			Callback = function(col)
				draft[role] = col
				applyLiveDraft()
			end,
		})
	end

	local function customNamesList()
		local list = {}
		for k in pairs(CustomThemes) do list[#list + 1] = k end
		table.sort(list)
		return list
	end

	local savedDD
	local function refreshThemeLists(selectName)
		themeDD.Refresh(Lib.ThemeNames, true)
		if selectName then themeDD.Set(selectName, true) end
		if savedDD then
			local cl = customNamesList()
			savedDD.Refresh(#cl > 0 and cl or { "(None)" }, false)
		end
	end

	studio:AddDivider("Presets & Sharing")

	studio:AddButton({
		Name = "Load Active Theme Colors",
		Desc = "Copies the current theme into the editor",
		Callback = function()
			loadIntoDraft(Themes[State.Theme] or Themes.Versik)
			Window:Notify("Theme Studio", "Loaded active theme tokens.", 2.2, "Info")
		end,
	})

	studio:AddButton({
		Name = "Generate Balanced Dark Palette",
		Desc = "Builds a low-saturation slate theme from a random accent hue",
		Callback = function()
			local h = random()
			local h2 = (h + 0.05) % 1
			local gen = theme(
				Color3.fromHSV(h, 0.18, 0.06),
				Color3.fromHSV(h, 0.18, 0.09),
				Color3.fromHSV(h, 0.17, 0.13),
				Color3.fromHSV(h, 0.16, 0.17),
				Color3.fromHSV(h, 0.16, 0.24),
				Color3.fromHSV(h, 0.68, 0.96),
				Color3.fromHSV(h, 0.03, 0.96),
				Color3.fromHSV(h, 0.08, 0.62),
				Color3.fromHSV(h2, 0.68, 0.96)
			)
			loadIntoDraft(gen)
			applyLiveDraft()
		end,
	})

	studio:AddButton({
		Name = "Save & Apply Preset",
		Desc = "Persists this theme to your gallery and config",
		Callback = function()
			local clean = (nameBox.Get() or draftName):gsub("^%s+", ""):gsub("%s+$", "")
			if clean == "" or clean == "__LivePreview" then clean = "Custom Theme" end
			if BuiltInThemes[clean] then
				clean = clean .. " (Custom)"
				nameBox.Set(clean)
			end
			Lib:AddTheme(clean, table.clone(draft), true)
			refreshThemeLists(clean)
			Window:SetTheme(clean)
			Lib:SaveConfig()
			Window:Notify("Theme Studio", "Saved '" .. clean .. "'.", 2.5, "Success")
		end,
	})

	local initCustom = customNamesList()
	savedDD = studio:AddDropdown({
		Name = "Saved Presets",
		Options = #initCustom > 0 and initCustom or { "(None)" },
		Callback = function(sel)
			if CustomThemes[sel] then
				nameBox.Set(sel)
				draftName = sel
				loadIntoDraft(CustomThemes[sel])
				Window:SetTheme(sel)
			end
		end,
	})

	studio:AddButton({
		Name = "Delete Selected Preset",
		Callback = function()
			local sel = savedDD.Get()
			if sel and CustomThemes[sel] then
				Lib:RemoveCustomTheme(sel)
				refreshThemeLists(State.Theme)
				Window:Notify("Theme Studio", "Removed '" .. sel .. "'.", 2.2, "Warning")
			else
				Window:Notify("Theme Studio", "Select a saved custom preset first.", 2.2, "Info")
			end
		end,
	})

	local importCode = ""
	local codeBox = studio:AddTextbox({
		Name = "Share JSON", Placeholder = "Paste theme JSON...",
		Callback = function(t) importCode = t end,
	})

	studio:AddButton({
		Name = "Export Theme JSON",
		Callback = function()
			local payload = HttpService:JSONEncode({ name = nameBox.Get() or draftName, colors = serializeTheme(draft) })
			codeBox.Set(payload)
			local copy = setclipboard or toclipboard or (Clipboard and Clipboard.set)
			if typeof(copy) == "function" then
				pcall(copy, payload)
				Window:Notify("Theme Studio", "Theme JSON copied to clipboard.", 2.5, "Success")
			else
				Window:Notify("Theme Studio", "Placed JSON in Share field.", 2.5, "Info")
			end
		end,
	})

	studio:AddButton({
		Name = "Import Theme JSON",
		Callback = function()
			local raw = codeBox.Get()
			if not raw or raw == "" then raw = importCode end
			local ok, decoded = pcall(function() return HttpService:JSONDecode(raw or "") end)
			if not ok or type(decoded) ~= "table" then
				Window:Notify("Theme Studio", "Invalid JSON string.", 2.5, "Error")
				return
			end
			local parsed = deserializeTheme(decoded.colors or decoded)
			if not parsed then
				Window:Notify("Theme Studio", "Could not read theme colors.", 2.5, "Error")
				return
			end
			if type(decoded.name) == "string" and decoded.name ~= "" then
				draftName = decoded.name
				nameBox.Set(draftName)
			end
			loadIntoDraft(parsed)
			applyLiveDraft()
			Window:Notify("Theme Studio", "Imported palette. Click Save to keep it.", 2.5, "Success")
		end,
	})
end

--------------------------------------------------------------------------------
-- APPEARANCE TAB (call it LAST in the loader)
--------------------------------------------------------------------------------
function Lib:BuildAppearance()
	local Window = Registry.window
	local look = Window:AddTab("Appearance", "sliders")
	local F, S, K, L = UI.fx, UI.stats, UI.keys, UI.look
	local function pct(x) return floor(x * 100 + 0.5) end

	local colors = look:AddSection("Theme & Accent", "Left")
	local themeDD = colors:AddDropdown({ Name = "Theme", Options = Lib.ThemeNames, Default = State.Theme, Search = true, Callback = function(n) Window:SetTheme(n) end })
	colors:AddThemeGallery({ Callback = function(n) Window:SetTheme(n) end })
	Window:OnThemeChanged(function(n) themeDD.Set(n, true) end)
	local useCustom = State.BaseAccent ~= nil
	local customColor = State.BaseAccent or C("Accent")
	colors:AddToggle({ Name = "Custom Accent", Desc = "Override the active theme accent color", Default = useCustom, Callback = function(on)
		useCustom = on
		Window:SetAccent(on and customColor or nil)
	end })
	colors:AddColorPicker({ Name = "Accent Color", Default = customColor, Callback = function(col)
		customColor = col
		if useCustom then Window:SetAccent(col) end
	end })
	colors:AddToggle({ Name = "Cycle Rainbow Accent", Default = L.rainbow, Callback = function(v) Window:SetRainbow(v) end })
	colors:AddSlider({ Name = "Cycle Speed", Min = 10, Max = 300, Default = pct(L.rainbowSpeed), Step = 10, Suffix = "%", Callback = function(v) L.rainbowSpeed = v / 100; saveSoon() end })

	local winSec = look:AddSection("Window & Surface", "Left")
	winSec:AddSlider({ Name = "Surface Opacity", Min = 40, Max = 100, Default = pct(L.opacity), Suffix = "%", Callback = function(v) Window:SetOpacity(v / 100) end })
	winSec:AddSlider({ Name = "Corner Radius", Min = 0, Max = 150, Default = pct(L.rounding), Step = 5, Suffix = "%", Callback = function(v) Window:SetRounding(v / 100) end })
	winSec:AddSlider({ Name = "Interface Scale", Min = 65, Max = 140, Default = pct(L.scale), Step = 5, Suffix = "%", Callback = function(v) Window:SetScale(v / 100) end })
	winSec:AddToggle({ Name = "Fade While Moving", Desc = "Reduces window opacity during movement", Default = L.moveFade, Callback = function(v) Window:SetMoveFade(v) end })
	winSec:AddSlider({ Name = "Movement Fade", Min = 10, Max = 80, Default = pct(L.moveFadeAmount), Step = 5, Suffix = "%", Callback = function(v) Window:SetMoveFadeAmount(v / 100) end })
	winSec:AddToggle({ Name = "World Blur", Desc = "Applies depth blur while open", Default = L.blur, Callback = function(v) Window:SetBlur(v) end })
	winSec:AddToggle({ Name = "Animated Rim", Desc = "Rotating gradient border stroke", Default = L.border, Callback = function(v) Window:SetBorder(v) end })
	winSec:AddToggle({ Name = "Outer Glow", Default = L.glow, Callback = function(v) Window:SetGlow(v) end })
	winSec:AddToggle({ Name = "Click Ripples", Default = L.ripple, Callback = function(v) Window:SetRipple(v) end })
	winSec:AddToggle({ Name = "Hover Sheen", Default = L.shimmer, Callback = function(v) Window:SetShimmer(v) end })
	winSec:AddToggle({ Name = "Corner Watermark", Desc = "Subtle 'V' emblem inside window", Default = L.vBg, Callback = function(v) Window:SetVBackdrop(v, nil, nil, nil) end })
	if not IsMobile then
		local menuKey = Enum.KeyCode.RightShift
		if K.menu ~= "" then
			local ok, k = pcall(function() return Enum.KeyCode[K.menu] end)
			if ok and k then menuKey = k end
		end
		winSec:AddKeybind({ Name = "Toggle Menu Key", Default = menuKey, Callback = function(k) Window:SetKey(k) end })
	end

	local statSec = look:AddSection("Telemetry Bar", "Left")
	statSec:AddToggle({ Name = "Show Telemetry Bar", Default = S.on, Callback = function(v) Hud.SetStat("on", v) end })
	statSec:AddToggle({ Name = "Brand Mark", Default = S.logo, Callback = function(v) Hud.SetStat("logo", v) end })
	statSec:AddToggle({ Name = "Display Name", Default = S.name, Callback = function(v) Hud.SetStat("name", v) end })
	statSec:AddToggle({ Name = "Frame Rate", Default = S.fps, Callback = function(v) Hud.SetStat("fps", v) end })
	statSec:AddToggle({ Name = "Network Ping", Default = S.ping, Callback = function(v) Hud.SetStat("ping", v) end })
	statSec:AddToggle({ Name = "Server Count", Default = S.players, Callback = function(v) Hud.SetStat("players", v) end })
	statSec:AddToggle({ Name = "Clock", Default = S.time, Callback = function(v) Hud.SetStat("time", v) end })
	statSec:AddToggle({ Name = "Status Indicators", Default = S.quality, Callback = function(v) Hud.SetStat("quality", v) end })
	statSec:AddSlider({ Name = "Scale", Min = 65, Max = 150, Default = pct(S.scale), Step = 5, Suffix = "%", Callback = function(v) Hud.SetStat("scale", v / 100) end })
	statSec:AddDropdown({ Name = "Anchor", Options = Lib.StatsPresets, Default = S.preset, Callback = function(n) Hud.SetStat("preset", n) end })
	statSec:AddButton({ Name = "Reset Position", Callback = function() Hud.ResetStats() end })

	if not IsMobile then
		local keySec = look:AddSection("Keybind HUD", "Left")
		keySec:AddToggle({ Name = "Show Keybind HUD", Default = K.on, Callback = function(v) Hud.SetKeys("on", v) end })
		keySec:AddToggle({ Name = "List Unbound Modules", Default = K.showUnbound, Callback = function(v) Hud.SetKeys("showUnbound", v) end })
		keySec:AddSlider({ Name = "Max Visible Rows", Min = 4, Max = 16, Default = K.maxRows, Callback = function(v) Hud.SetKeys("maxRows", v) end })
		keySec:AddSlider({ Name = "Scale", Min = 65, Max = 140, Default = pct(K.scale), Step = 5, Suffix = "%", Callback = function(v) Hud.SetKeys("scale", v / 100) end })
		keySec:AddButton({ Name = "Reset Position", Callback = function() Hud.ResetKeys() end })
	end

	buildThemeStudio(look, Window, themeDD)

	local fxSec = look:AddSection("Ambient Backdrop", "Right")
	fxSec:AddToggle({ Name = "Enable Ambience", Default = F.on, Callback = function(v) FX.Set("on", v) end })
	fxSec:AddToggle({ Name = "Only While Open", Default = F.menuOnly, Callback = function(v) FX.Set("menuOnly", v) end })
	fxSec:AddDropdown({ Name = "Preset", Options = Lib.StyleNames, Default = F.style, Search = true, Callback = function(n) FX.Set("style", n) end })
	fxSec:AddDropdown({ Name = "Color Source", Options = { "Theme", "Style" }, Default = F.tint, Callback = function(n) FX.Set("tint", n) end })
	fxSec:AddSlider({ Name = "Intensity", Min = 10, Max = 100, Default = pct(F.opacity), Suffix = "%", Callback = function(v) FX.Set("opacity", v / 100) end })
	fxSec:AddSlider({ Name = "Density", Min = 20, Max = 250, Default = pct(F.density), Step = 10, Suffix = "%", Callback = function(v) FX.Set("density", v / 100) end })
	fxSec:AddSlider({ Name = "Motion Speed", Min = 20, Max = 250, Default = pct(F.speed), Step = 10, Suffix = "%", Callback = function(v) FX.Set("speed", v / 100) end })
	fxSec:AddToggle({ Name = "Soft Bokeh", Default = F.bokeh, Callback = function(v) FX.Set("bokeh", v) end })
	fxSec:AddToggle({ Name = "Edge Vignette", Default = F.vignette, Callback = function(v) FX.Set("vignette", v) end })
	if not IsMobile then
		fxSec:AddToggle({ Name = "Cursor Trail", Default = F.trail, Callback = function(v) FX.Set("trail", v) end })
	end
	fxSec:AddToggle({ Name = "Click Particles", Default = F.burst, Callback = function(v) FX.Set("burst", v) end })

	local cfgSec = look:AddSection("Configuration & Launcher", "Right")
	local lLetter, lSize = "V", Lib.IsMobile and 46 or 40
	cfgSec:AddTextbox({ Name = "Launcher Label", Default = "V", Placeholder = "V", MaxLength = 2, Callback = function(t)
		if t ~= "" then lLetter = t; Window:SetLauncher(lLetter, lSize) end
	end })
	cfgSec:AddButton({ Name = "Minimize to Launcher", Callback = function() Window:SetVisible(false) end })
	cfgSec:AddToggle({ Name = "Auto-Save Config", Desc = "Saves settings to " .. CONFIG_FILE, Default = Lib.AutoSave, Callback = function(v) Lib.AutoSave = v end })
	cfgSec:AddButton({ Name = "Save Configuration Now", Callback = function()
		Lib:SaveConfig()
		if HAS_FS then Window:Notify("Configuration", "Saved to " .. CONFIG_FILE, 2.5, "Success")
		else Window:Notify("Configuration", "Executor does not support file saving.", 2.5, "Warning") end
	end })

	self:BuildDiscord()
end

--------------------------------------------------------------------------------
-- FEATURE REGISTRY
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
			for i = 1, #h.sync do h.sync[i](v) end
		end
		tog = sec:AddToggle({ Name = def.Name, Desc = def.Desc, Callback = function(v) set(v, "ui") end })
		h.Set = function(v) set(v, "api") end
	end

	local settings = def.Settings
	if settings then
		for i = 1, #settings do
			local o = table.clone(settings[i])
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
	Registry.list[#Registry.list + 1] = def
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
	end)
	for i = 1, #Registry.list do build(Registry.list[i]) end
	task.defer(function()
		if Registry.window == w and not Registry._discordBuilt then
			self:BuildDiscord()
		end
	end)
	return w
end

return Lib -- must be the last line of the core file

-- XIT DA FACÇÃO v6.0 MEGA UPDATE | delta | vermelho & preto | TFJ
local cloneref = cloneref or function(o) return o end
local function svc(n) return cloneref(game:GetService(n)) end
local Players, RunService, UIS, TweenService = svc("Players"), svc("RunService"), svc("UserInputService"), svc("TweenService")
local CoreGui, Workspace, VirtualUser = svc("CoreGui"), svc("Workspace"), svc("VirtualUser")
local LP = Players.LocalPlayer
local env = (getgenv and getgenv()) or _G
if env.XitCleanup then pcall(env.XitCleanup) end

local function getCam() return Workspace.CurrentCamera end
local conns = {}
local function track(c) conns[#conns + 1] = c return c end

local pcache = setmetatable({}, {__mode = "k"})
local function P(o, k, v)
	local c = pcache[o]
	if not c then c = {}; pcache[o] = c end
	if c[k] ~= v then c[k] = v; o[k] = v end
end

---------------------------------------------------------------- CONFIG
local KEY_HASH = "ef982082"

local COLORS = {
	{"Vermelho", Color3.fromRGB(255, 35, 55)},
	{"Branco", Color3.fromRGB(255, 255, 255)},
	{"Rosa", Color3.fromRGB(255, 90, 140)},
	{"Laranja", Color3.fromRGB(255, 130, 0)},
	{"Ciano", Color3.fromRGB(0, 220, 255)},
	{"Verde", Color3.fromRGB(60, 255, 100)},
}
local COLOR_NAMES = {}
for i, c in ipairs(COLORS) do COLOR_NAMES[i] = c[1] end
local function col(i) return COLORS[i][2] end
local WHITE, BLACK = Color3.new(1, 1, 1), Color3.new(0, 0, 0)
local RED = Color3.fromRGB(255, 35, 55)

local PRIORITY_NAMES = {"Todos os inimigos", "Mais próximo de mim", "Jogador selecionado"}

local S = {
	-- aimbot
	aimOn = false, aimMode = 1, aimPart = 1, aimSmooth = 40, aimFov = 150, aimShowFov = true, aimFovColor = 1,
	aimDist = 1000, aimTeam = true, aimWall = true, aimPredOn = false, aimPred = 0.12,
	aimTarget = 1, aimSticky = false, aimYOff = 0, aimLine = false, ignFriends = false, aimOnlyTarget = false,
	-- triggerbot / autoclique / reach
	trigOn = false, trigDelay = 0.12, clickOn = false, clickRate = 0.1, reachOn = false, reachSize = 12,
	-- hitbox (com prioridade)
	hbOn = false, hbW = 8, hbH = 8, hbTrans = 0.7, hbColor = 1, hbTeam = true, hbPart = 1, hbPriority = 1,
	-- head size (com prioridade)
	hsOn = false, hsSize = 6, hsHeight = 1, hsMode = 1, hsTrans = 0.5, hsColor = 1, hsPaint = false, hsTeam = true, hsDist = 500, hsPriority = 1,
	-- dano
	dmgOn = false, dmgMode = 2, dmgWant = 40, dmgBase = 10, dmgReach = 15, dmgTeam = true,
	-- mira customizada
	crossOn = false, crossStyle = 1, crossSize = 10, crossGap = 4, crossThick = 2, crossColor = 1, crossDot = true, crossX = 0, crossY = 0, crossLink = false,
	-- esp
	espOn = false, espFps = 90, espMaxDist = 2000, espTeam = true, espTeamColor = false, espColor = 1,
	espBox = true, espBoxStyle = 1, espFill = false, espFillOp = 0.15,
	espName = true, espNameMode = 1, espDist = true, espHealth = true, espWeapon = false, espTextSize = 13,
	espTracer = false, espTracerFrom = 1, espSkeleton = false, espHead = false,
	espChams = false, espChamsFill = 0.5, espArrow = false, espArrowR = 160,
	radarOn = false, radarSize = 140, radarRange = 250, radarTeam = true, radarPos = 2,
	itemEsp = false, itemEspDist = 500, itemEspColor = 2,
	-- movimento
	flyOn = false, flySpeed = 60, speedOn = false, speedMode = 1, speed = 40,
	jumpOn = false, jump = 90, infJump = false, noclip = false, bhop = false,
	nofall = false, antiVoid = false, voidY = -300,
	spinOn = false, spinSpeed = 720, gravOn = false, gravity = 100,
	fovOn = false, camFov = 90, afk = true, tpName = "—",
	clickTp = false, wpPick = "—",
	pullOn = false, pullDist = 4, pullHeight = 2,
	orbitOn = false, orbitSpeed = 2, orbitDist = 8, followOn = false, followDist = 5,
	freecam = false, fcSpeed = 60, zoomInf = false,
	-- troll
	godOn = false,
	invisOn = false, invisAlpha = 1, invisName = true, invisGhost = false,
	-- torcida
	teamPick = "—", teamLocal = false,
	-- jogadores
	plPick = "—",
	-- mundo
	fullbright = false, brightness = 2, noFog = false, clockOn = false, clockT = 14,
	xray = false, xrayAlpha = 0.6, autoRejoin = false,
	-- otimizacao
	opLow = false, opQuality = 1, opNoShadow = false, opNoFx = false, opNoPart = false, opNoLight = false,
	opNoTex = false, opPlastic = false, opNoSound = false, opWater = false, opNoGrass = false,
	opHideAcc = false, opFpsCap = false, opCap = 60, opNo3D = false,
	-- seguranca
	hideBlur = false, ghostBtn = false, ghostCorner = 1, panicKey = "End", menuKey = "RightShift", panicMode = 2,
	-- config / painel
	uiAnim = true, uiFps = true, uiScaleMul = 1, notif = true, cfgPick = "—",
}

local C = {
	bg = Color3.fromRGB(9, 9, 12), panel = Color3.fromRGB(14, 14, 18), card = Color3.fromRGB(20, 20, 26),
	row = Color3.fromRGB(28, 28, 36), rowHover = Color3.fromRGB(37, 37, 47), line = Color3.fromRGB(41, 41, 53),
	red = Color3.fromRGB(235, 25, 45), redDark = Color3.fromRGB(105, 8, 18), redSoft = Color3.fromRGB(44, 15, 20),
	text = Color3.fromRGB(240, 240, 244), dim = Color3.fromRGB(130, 130, 144), off = Color3.fromRGB(53, 53, 65),
	good = Color3.fromRGB(60, 220, 120), warn = Color3.fromRGB(255, 180, 60),
}
local HIDE = {on = false, auto = false, clean = false, snap = nil}
local wl = {}
local M = {cleanups = {}}
local function onCleanup(f) M.cleanups[#M.cleanups + 1] = f end

---------------------------------------------------------------- HELPERS
local friends = {}
local function isEnemy(p, check)
	if wl[p] or (S.ignFriends and friends[p]) then return false end
	if not check then return true end
	if not LP.Team or not p.Team then return true end
	return p.Team ~= LP.Team
end
local function new(cls, props, parent)
	local i = Instance.new(cls)
	for k, v in pairs(props) do i[k] = v end
	if parent then i.Parent = parent end
	return i
end
local function tl(parent, props)
	props.BackgroundTransparency = props.BackgroundTransparency or 1
	props.Font = props.Font or Enum.Font.Gotham
	props.TextColor3 = props.TextColor3 or C.text
	return new("TextLabel", props, parent)
end
local function rnd(n)
	local t = {}
	for i = 1, n do t[i] = string.char(math.random(97, 122)) end
	return table.concat(t)
end
local function corner(i, r) return new("UICorner", {CornerRadius = UDim.new(0, r or 6)}, i) end
local function stroke(i, c, t, tr)
	return new("UIStroke", {Color = c, Thickness = t or 1, Transparency = tr or 0, ApplyStrokeMode = Enum.ApplyStrokeMode.Border}, i)
end
local function tw(i, props, t)
	if not S.uiAnim then
		for k, v in pairs(props) do i[k] = v end
		return
	end
	TweenService:Create(i, TweenInfo.new(t or 0.15, Enum.EasingStyle.Quad, Enum.EasingDirection.Out), props):Play()
end

local gui = new("ScreenGui", {
	Name = rnd(12), ResetOnSpawn = false, IgnoreGuiInset = true,
	ZIndexBehavior = Enum.ZIndexBehavior.Sibling, DisplayOrder = 999,
})
pcall(function() if syn and syn.protect_gui then syn.protect_gui(gui) elseif protect_gui then protect_gui(gui) end end)
local okp = pcall(function() gui.Parent = (gethui and gethui()) or CoreGui end)
if not okp or not gui.Parent then gui.Parent = LP:WaitForChild("PlayerGui") end

local holder = Instance.new("Folder")
holder.Name = rnd(10)
if not pcall(function() holder.Parent = CoreGui end) or not holder.Parent then holder.Parent = getCam() end

---------------------------------------------------------------- LOGO TFJ (PNG sem fundo, embutido)
local LOGO_B64 = table.concat({
"iVBORw0KGgoAAAANSUhEUgAAAIAAAACACAMAAAD04JH5AAABgFBMVEXio1VdXiLZGxsgTiJwZV2mmVWpnJygVxrgVizUqaijYFilnS7UbFieGx3uzhPDDBHXpDAUJyWOAABijSicBwrjzVrMAADf09IvLEg6DwCgCQodgzNpJyN2AAA/QkV/hIW9xie8wMHIEhIAAAAE",
"AQHLFBfFBAbDjEm0FRe1BAduBwhPCAkwBwiMAwTMlFGRFRe4hkyPZjlOOCZuEhN1VjQwJhYSFQtpSS+PaERTFBOoeUgrGBHMJRpVRSmxAAD/AACIWzJNNRl5AAC0HCHGGyHLSCmZc0msdjbMZzMyNhhJKRTPVy+wWCuxaDFzZi60JhTLOSXMJSSSBAaxCQ2TdjOyCg6t",
"NxixSCbNdjWRJxCvIyU1KSJSVilwNxdQRRdyJhCQRycUJhF0dDK5DBGPOBc4NSdERkhpRhevhDPJNhu0OSgFdzNUAAByAAH7+/uUBAfKhjt0WEWuRhoyAABqNyaThTlGLSLTo1ACajE7RiVQAACTOiizk1DNeUORRBiqBglJ4D1VAAAAgHRSTlP//+//////////////",
"8/+W//8f/53/Bf//G1j//0T/////fgD+/v7//v7+/v7+//7////+///////+/////wMB//8H//7/////////////////Tov/r//////////////////O//////////8OL/9u////Cf///////yj/////dmfNINAAAB9DSURBVHjarXyHY9tGsj7ULFlyi3255N67935F",
"CxCLDhCFJACbFMVe1SWry1JUzkWWe1zyr7+ZXZAiZTlx8g6xaUokMN9O+WZ2dzbC7J+55v6e/Pts6e7dFXl+XsRrYf7J3btLi/efss/+/vDRn3mk8CekP2Svi7+tMLGPi7qSXLpcZL/62/9/wUA8+hMYvhfAIyb92RIIn5eVtEq+urSsYoJGbt9dfAXffDj3bwUwhyO6",
"v3RbFM20Rn7n0rImaGKJY/i3AXgE4ud+ewLS+wPX0opiynhR9qor6ezlZzJgeIa4/y0AcPTPli6la2m9CBLEUVES+9covshmD4UGerj7H9+lBeE7Rr+4Is4nms+aMpcoowuq2ew/s3CBH8q93/dslJXF0e+B8AcA4Pb7K6KcTaQnMpTstfZXFY5C5hhUDuHRo78OAMQ/",
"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"
})

local function b64decode(data)
	local lut = {}
	local alphabet = "ABCDEFGHIJKLMNOPQRSTUVWXYZabcdefghijklmnopqrstuvwxyz0123456789+/"
	for i = 1, #alphabet do lut[alphabet:byte(i)] = i - 1 end
	local out, buf, bits = {}, 0, 0
	local chunk = {}
	for i = 1, #data do
		local v = lut[data:byte(i)]
		if v then
			buf = buf * 64 + v
			bits = bits + 6
			if bits >= 8 then
				bits = bits - 8
				local div = 2 ^ bits
				local byte = math.floor(buf / div)
				buf = buf - byte * div
				chunk[#chunk + 1] = string.char(byte)
				if #chunk >= 4096 then out[#out + 1] = table.concat(chunk); chunk = {} end
			end
		end
	end
	out[#out + 1] = table.concat(chunk)
	return table.concat(out)
end

local LOGO
do
	local ok = pcall(function()
		if not (writefile and getcustomasset) then return end
		local fname = "tfj_logo_v2.png"
		if not (isfile and isfile(fname)) then writefile(fname, b64decode(LOGO_B64)) end
		LOGO = getcustomasset(fname)
	end)
	if not ok then LOGO = nil end
end

local function logoImage(cls, props, parent)
	if LOGO then
		props.Image = LOGO
		props.BackgroundTransparency = 1
		props.ScaleType = Enum.ScaleType.Fit
		return new(cls, props, parent), true
	end
	return nil, false
end

---------------------------------------------------------------- SISTEMA DE KEY (v6, profissional)
local AUTO_LOGIN = false
local KEY_FILE = "XIT_TFJ/acesso.dat"

local function hashKey(s)
	local x = 2166136261
	for i = 1, #s do
		x = bit32.bxor(x, s:byte(i))
		x = (x * 65599) % 4294967296
	end
	x = bit32.bxor(x, bit32.rshift(x, 13))
	x = (x * 40503) % 4294967296
	x = bit32.bxor(x, bit32.rshift(x, 16))
	return string.format("%08x", x)
end

local function runGate()
	local okf, saved = pcall(function() return isfile and isfile(KEY_FILE) and readfile(KEY_FILE) end)
	if okf and saved == KEY_HASH then AUTO_LOGIN = true return true end

	local passed, closed = false, false
	local vp = getCam().ViewportSize
	local ks = math.clamp(math.min(vp.X / 440, vp.Y / 460), 0.55, 1.1)

	local dim = new("Frame", {Size = UDim2.fromScale(1, 1), BackgroundColor3 = BLACK, BackgroundTransparency = 0.35, BorderSizePixel = 0, Active = true}, gui)
	local kw = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(392, 412),
		BackgroundColor3 = C.bg, BorderSizePixel = 0, Active = true,
	}, gui)
	corner(kw, 18)
	stroke(kw, C.line, 1)
	new("UIScale", {Scale = ks}, kw)
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(Color3.fromRGB(17, 9, 11), Color3.fromRGB(6, 6, 7))}, kw)
	local topbar = new("Frame", {Size = UDim2.new(1, -40, 0, 3), Position = UDim2.fromOffset(20, 0), BackgroundColor3 = C.red, BorderSizePixel = 0}, kw)
	corner(topbar, 2)
	new("UIGradient", {Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, C.redDark), ColorSequenceKeypoint.new(0.5, RED), ColorSequenceKeypoint.new(1, C.redDark),
	})}, topbar)

	local badge = tl(kw, {
		Text = "MEGA UPDATE", Size = UDim2.fromOffset(110, 20), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 14),
		BackgroundTransparency = 0, BackgroundColor3 = C.redSoft, TextColor3 = C.red, Font = Enum.Font.GothamBlack, TextSize = 10,
	})
	corner(badge, 10)
	stroke(badge, C.redDark, 1)

	local lg = logoImage("ImageLabel", {Size = UDim2.fromOffset(96, 96), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 44)}, kw)
	if not lg then
		lg = tl(kw, {
			Text = "TFJ", Size = UDim2.fromOffset(88, 88), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 48),
			BackgroundTransparency = 0, BackgroundColor3 = C.red, TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 28,
		})
		corner(lg, 44)
	end
	tl(kw, {Text = "XIT DA FACÇÃO", Size = UDim2.new(1, 0, 0, 24), Position = UDim2.fromOffset(0, 148), TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 22})
	tl(kw, {Text = "TORCIDA FACÇÃO JOVEM  •  PAINEL PROFISSIONAL", Size = UDim2.new(1, 0, 0, 14), Position = UDim2.fromOffset(0, 174), TextColor3 = C.red, Font = Enum.Font.GothamBold, TextSize = 10})
	new("Frame", {Size = UDim2.new(1, -56, 0, 1), Position = UDim2.fromOffset(28, 202), BackgroundColor3 = C.line, BorderSizePixel = 0}, kw)
	tl(kw, {Text = "LICENÇA DE ACESSO", Size = UDim2.new(1, -56, 0, 14), Position = UDim2.fromOffset(28, 210), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left})

	local inp = new("Frame", {Size = UDim2.new(1, -56, 0, 46), Position = UDim2.fromOffset(28, 230), BackgroundColor3 = C.row, BorderSizePixel = 0}, kw)
	corner(inp, 11)
	local inpStroke = stroke(inp, C.line, 1)
	local pill = tl(inp, {Text = "KEY", Size = UDim2.fromOffset(50, 46), BackgroundTransparency = 0, BackgroundColor3 = C.red, TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 12})
	corner(pill, 11)
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(RED, C.redDark)}, pill)
	local box = new("TextBox", {
		Text = "", PlaceholderText = "TFJ-XXXX-XXX", PlaceholderColor3 = C.dim, ClearTextOnFocus = false,
		Size = UDim2.new(1, -66, 1, 0), Position = UDim2.fromOffset(60, 0), BackgroundTransparency = 1,
		TextColor3 = WHITE, Font = Enum.Font.GothamMedium, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left,
	}, inp)
	box.Focused:Connect(function() inpStroke.Color = C.red end)
	box.FocusLost:Connect(function() inpStroke.Color = C.line end)

	local msg = tl(kw, {Text = "", Size = UDim2.new(1, -56, 0, 16), Position = UDim2.fromOffset(28, 282), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 11})

	local remember = true
	local chk = new("TextButton", {Text = "", Size = UDim2.fromOffset(18, 18), Position = UDim2.fromOffset(28, 306), BackgroundColor3 = C.row, AutoButtonColor = false}, kw)
	corner(chk, 5)
	stroke(chk, C.line, 1)
	local chkFill = new("Frame", {Size = UDim2.fromOffset(10, 10), Position = UDim2.fromOffset(4, 4), BackgroundColor3 = C.red, BorderSizePixel = 0}, chk)
	corner(chkFill, 3)
	chk.Activated:Connect(function() remember = not remember; chkFill.Visible = remember end)
	tl(kw, {Text = "Lembrar meu acesso neste dispositivo", Size = UDim2.new(1, -64, 0, 18), Position = UDim2.fromOffset(54, 306), TextColor3 = C.dim, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left})

	local btn = new("TextButton", {
		Text = "VALIDAR ACESSO", Size = UDim2.new(1, -56, 0, 48), Position = UDim2.fromOffset(28, 338), BackgroundColor3 = C.red,
		TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 14, AutoButtonColor = false,
	}, kw)
	corner(btn, 11)
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(RED, C.redDark)}, btn)

	local prog = new("Frame", {Size = UDim2.new(1, -56, 0, 48), Position = UDim2.fromOffset(28, 338), BackgroundTransparency = 1, Visible = false}, kw)
	local progLbl = tl(prog, {Text = "", Size = UDim2.new(1, 0, 0, 20), TextColor3 = C.text, Font = Enum.Font.GothamMedium, TextSize = 12})
	local track0 = new("Frame", {Size = UDim2.new(1, 0, 0, 6), Position = UDim2.fromOffset(0, 28), BackgroundColor3 = C.row, BorderSizePixel = 0}, prog)
	corner(track0, 3)
	local fill = new("Frame", {Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = C.red, BorderSizePixel = 0}, track0)
	corner(fill, 3)

	tl(kw, {Text = "v6.0  •  mega update  •  acesso protegido", Size = UDim2.new(1, 0, 0, 14), Position = UDim2.new(0, 0, 1, -24), TextColor3 = C.dim, TextSize = 10})
	local xb = new("TextButton", {
		Text = "X", Size = UDim2.fromOffset(26, 24), Position = UDim2.new(1, -36, 0, 12), BackgroundColor3 = C.row, TextColor3 = C.dim,
		Font = Enum.Font.GothamBold, TextSize = 12, AutoButtonColor = false,
	}, kw)
	corner(xb, 6)
	xb.Activated:Connect(function() closed = true end)

	local fails, lockUntil, busy = 0, 0, false
	local function setMsg(t, c) msg.Text = t; msg.TextColor3 = c or C.dim end
	local function attempt()
		if busy or os.clock() < lockUntil then return end
		local typed = box.Text:gsub("%s+", ""):upper()
		if typed == "" then setMsg("Digite a sua key", C.red) return end
		busy = true
		if hashKey(typed) == KEY_HASH then
			setMsg("Licença válida", C.good)
			inpStroke.Color = C.good
			if remember then
				pcall(function()
					if makefolder and isfolder and not isfolder("XIT_TFJ") then makefolder("XIT_TFJ") end
					if writefile then writefile(KEY_FILE, KEY_HASH) end
				end)
			end
			btn.Visible = false
			prog.Visible = true
			for _, st in ipairs({{"Validando licença...", 0.3}, {"Carregando módulos...", 0.65}, {"Montando interface...", 1}}) do
				progLbl.Text = st[1]
				tw(fill, {Size = UDim2.new(st[2], 0, 1, 0)}, 0.35)
				task.wait(0.35)
			end
			passed = true
		else
			fails = fails + 1
			inpStroke.Color = C.red
			local base = inp.Position
			for _ = 1, 3 do
				inp.Position = base + UDim2.fromOffset(6, 0); task.wait(0.04)
				inp.Position = base - UDim2.fromOffset(6, 0); task.wait(0.04)
			end
			inp.Position = base
			if fails >= 5 then
				lockUntil = os.clock() + 30
				fails = 0
				task.spawn(function()
					while os.clock() < lockUntil and kw.Parent do
						setMsg("Muitas tentativas. Aguarde " .. math.ceil(lockUntil - os.clock()) .. "s", C.red)
						task.wait(0.25)
					end
					if kw.Parent then setMsg("") end
				end)
			else
				setMsg("Key inválida (" .. fails .. "/5)", C.red)
			end
			busy = false
		end
	end
	btn.Activated:Connect(attempt)
	box.FocusLost:Connect(function(enter) if enter then attempt() end end)

	while not passed and not closed do task.wait(0.1) end
	pcall(function() kw:Destroy() end)
	pcall(function() dim:Destroy() end)
	return passed
end

if not runGate() then
	pcall(function() holder:Destroy() end)
	pcall(function() gui:Destroy() end)
	return
end

---------------------------------------------------------------- CACHE DE JOGADORES
local plist, info = {}, {}
local espObjs, highlights = {}, {}

plist.b = {}
local function build(p)
	local c = p.Character
	if not c then info[p] = nil return end
	if plist.b[p] == c then return end
	plist.b[p] = c
	task.spawn(function()
		local hum = c:WaitForChild("Humanoid", 8)
		local root = c:WaitForChild("HumanoidRootPart", 8)
		c:WaitForChild("Head", 3)
		if plist.b[p] == c then plist.b[p] = nil end
		if not hum or not root or p.Character ~= c then return end
		info[p] = {
			c = c, hum = hum, root = root, head = c:FindFirstChild("Head"),
			torso = c:FindFirstChild("UpperTorso") or c:FindFirstChild("Torso"),
		}
	end)
end
-- mantém o cache sempre alinhado com o personagem atual (respawn, troca de parte, carregamento lento)
local function reconcile()
	for _, p in ipairs(plist) do
		local c = p.Character
		local i = info[p]
		if c then
			if not i or i.c ~= c then
				build(p)
			else
				if not i.head or i.head.Parent ~= c then i.head = c:FindFirstChild("Head") end
				if i.root.Parent ~= c then i.root = c:FindFirstChild("HumanoidRootPart") or i.root end
				if not i.torso or i.torso.Parent ~= c then
					i.torso = c:FindFirstChild("UpperTorso") or c:FindFirstChild("Torso")
					i.skel = nil
				end
				if i.hum.Parent ~= c then i.hum = c:FindFirstChildOfClass("Humanoid") or i.hum end
			end
		elseif i then
			info[p] = nil
		end
	end
end

local function live(p)
	local i = info[p]
	if i and i.c.Parent and i.hum.Health > 0 then return i end
end

local function dropESP(p)
	local o = espObjs[p]
	if o then
		for _, d in ipairs(o.list) do pcall(function() d:Remove() end) end
		espObjs[p] = nil
	end
	if highlights[p] then highlights[p]:Destroy(); highlights[p] = nil end
end

local function addP(p)
	if p == LP or table.find(plist, p) then return end
	plist[#plist + 1] = p
	task.spawn(function()
		local ok, r = pcall(LP.IsFriendsWith, LP, p.UserId)
		if ok and r then friends[p] = true end
	end)
	track(p.CharacterAdded:Connect(function() info[p] = nil; plist.b[p] = nil; build(p) end))
	track(p.CharacterAppearanceLoaded:Connect(function() info[p] = nil; plist.b[p] = nil; build(p) end))
	track(p.CharacterRemoving:Connect(function() info[p] = nil end))
	build(p)
end
local function remP(p)
	local idx = table.find(plist, p)
	if idx then table.remove(plist, idx) end
	info[p] = nil
	plist.b[p] = nil
	friends[p] = nil
	dropESP(p)
end
track(Players.PlayerAdded:Connect(addP))
track(Players.PlayerRemoving:Connect(remP))
for _, p in ipairs(Players:GetPlayers()) do addP(p) end

-- lista de alvos já filtrada pela prioridade escolhida (usada por hitbox e head size)
-- 1 = todos os inimigos, 2 = só o mais próximo de mim, 3 = só o jogador selecionado em "Jogadores"
local function priorityTargets(mode, teamCheck, cpos)
	if mode == 3 then
		local p = Players:FindFirstChild(S.plPick or "")
		if p and isEnemy(p, teamCheck) then return {p} end
		return {}
	end
	if mode == 2 and cpos then
		local best, bd = nil, math.huge
		for _, p in ipairs(plist) do
			local i = info[p]
			if i and isEnemy(p, teamCheck) then
				local d = (i.root.Position - cpos).Magnitude
				if d < bd then bd = d; best = p end
			end
		end
		return best and {best} or {}
	end
	return plist
end

---------------------------------------------------------------- HITBOX / HEAD SIZE
local saved = setmetatable({}, {__mode = "k"})
local adorns = {}
local dirty = false

local function expand(part, size, trans, color)
	if not saved[part] then
		saved[part] = {
			Size = part.Size, Transparency = part.Transparency, CanCollide = part.CanCollide,
			Massless = part.Massless, Color = part.Color, Material = part.Material,
		}
	end
	if part.Size ~= size then part.Size = size end
	if part.CanCollide then part.CanCollide = false end
	if part.Name ~= "HumanoidRootPart" and not part.Massless then part.Massless = true end
	if trans and part.Transparency ~= trans then part.Transparency = trans end
	if color then
		if part.Color ~= color then part.Color = color end
		if part.Material ~= Enum.Material.Neon then part.Material = Enum.Material.Neon end
	end
	dirty = true
end
local function restore(part)
	local s = saved[part]
	if not s then return end
	pcall(function()
		part.Size = s.Size; part.Transparency = s.Transparency; part.CanCollide = s.CanCollide
		part.Massless = s.Massless; part.Color = s.Color; part.Material = s.Material
	end)
	saved[part] = nil
end
local function setSphere(head, on, radius, trans, color)
	local a = adorns[head]
	if on then
		if not a or not a.Parent then
			a = Instance.new("SphereHandleAdornment")
			a.AlwaysOnTop = true; a.ZIndex = 1; a.Adornee = head; a.Parent = holder
			adorns[head] = a
		end
		P(a, "Radius", radius); P(a, "Transparency", trans); P(a, "Color3", color)
	elseif a then
		a:Destroy(); adorns[head] = nil
	end
end
local function hitStep()
	local anyOn = S.hbOn or S.hsOn
	if not anyOn and not dirty then return end
	local cam = getCam()
	local cpos = cam and cam.CFrame.Position

	local hbTargets, hsTargets = {}, {}
	if S.hbOn then
		local set = {}
		for _, p in ipairs(priorityTargets(S.hbPriority, S.hbTeam, cpos)) do set[p] = true end
		hbTargets = set
	end
	if S.hsOn then
		local set = {}
		for _, p in ipairs(priorityTargets(S.hsPriority, S.hsTeam, cpos)) do set[p] = true end
		hsTargets = set
	end

	dirty = anyOn
	for _, p in ipairs(plist) do
		local i = info[p]
		if i then
			local alive = i.c.Parent and i.hum.Health > 0
			local hbOn = S.hbOn and alive and hbTargets[p]
			local want = (S.hbPart == 2 and i.torso) or i.root
			if hbOn and want == i.root then
				expand(i.root, Vector3.new(S.hbW, S.hbH, S.hbW), S.hbTrans, col(S.hbColor))
			else
				restore(i.root)
			end
			if i.torso then
				if hbOn and want == i.torso then
					expand(i.torso, Vector3.new(S.hbW, S.hbH, S.hbW), S.hbTrans, col(S.hbColor))
				else
					restore(i.torso)
				end
			end
			local head = i.head
			if head then
				local inRange = not cpos or (i.root.Position - cpos).Magnitude <= S.hsDist
				if S.hsOn and alive and inRange and hsTargets[p] then
					local sz = S.hsSize
					local mode = S.hsMode
					local trans = (mode == 2) and S.hsTrans or 1
					local paint = (mode == 2 and S.hsPaint) and col(S.hsColor) or nil
					expand(head, Vector3.new(sz, sz * S.hsHeight, sz), trans, paint)
					setSphere(head, mode == 3, math.max(sz, sz * S.hsHeight) / 2, S.hsTrans, col(S.hsColor))
				else
					restore(head)
					setSphere(head, false)
				end
			end
		end
	end
	for head, a in pairs(adorns) do
		if not head.Parent then a:Destroy(); adorns[head] = nil else P(a, "Visible", not HIDE.on) end
	end
end

local TR = {orbit = 0, nfHum = nil, nfApplied = false, saved = nil, specOn = false}

---------------------------------------------------------------- AIMBOT
local HAS_DRAW = false
pcall(function() local t = Drawing.new("Line"); t:Remove(); HAS_DRAW = true end)

local fovC = new("Frame", {AnchorPoint = Vector2.new(0.5, 0.5), BackgroundTransparency = 1, BorderSizePixel = 0, Visible = false}, gui)
new("UICorner", {CornerRadius = UDim.new(1, 0)}, fovC)
local fovS = stroke(fovC, RED, 1.5)
local rp = RaycastParams.new()
rp.FilterType = Enum.RaycastFilterType.Exclude
local lastFilter = 0
local lockedPart, aimLineD

local function screenCenter(cam)
	if UIS.TouchEnabled and not UIS.MouseEnabled then
		local vp = cam.ViewportSize
		if S.crossLink then return Vector2.new(vp.X / 2 + S.crossX, vp.Y / 2 + S.crossY) end
		return Vector2.new(vp.X / 2, vp.Y / 2)
	end
	return UIS:GetMouseLocation()
end

local function hasTool()
	local ch = LP.Character
	return ch and ch:FindFirstChildOfClass("Tool")
end

local function aimStep(cam, now)
	local showFov = S.aimOn and S.aimShowFov
	P(fovC, "Visible", showFov)
	if aimLineD and (HIDE.on or not (S.aimOn and S.aimLine)) then P(aimLineD, "Visible", false) end
	if not S.aimOn or TR.specOn then lockedPart = nil return end
	local center = screenCenter(cam)
	if showFov then
		P(fovC, "Size", UDim2.fromOffset(S.aimFov * 2, S.aimFov * 2))
		P(fovC, "Position", UDim2.fromOffset(center.X, center.Y))
		P(fovS, "Color", col(S.aimFovColor))
	end
	if S.aimMode == 2 and not UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2) then lockedPart = nil; if aimLineD then P(aimLineD, "Visible", false) end return end
	if S.aimMode == 3 and not hasTool() then lockedPart = nil; if aimLineD then P(aimLineD, "Visible", false) end return end

	if S.aimWall and now - lastFilter > 0.5 then
		lastFilter = now
		local f = {cam}
		if LP.Character then f[#f + 1] = LP.Character end
		for _, i in pairs(info) do f[#f + 1] = i.c end
		rp.FilterDescendantsInstances = f
	end

	local origin = cam.CFrame.Position
	local best, bestScore = nil, math.huge
	local ap = S.aimPart
	local fov, sticky, tmode = S.aimFov, S.aimSticky, S.aimTarget
	for _, p in ipairs(plist) do
		if isEnemy(p, S.aimTeam) and (not S.aimOnlyTarget or p.Name == S.plPick) then
			local i = live(p)
			if i then
				local part = (ap == 1 and i.head) or (ap == 2 and i.torso) or i.root
				if part then
					local pos = part.Position
					local d3 = (pos - origin).Magnitude
					if d3 <= S.aimDist then
						local v, on = cam:WorldToViewportPoint(pos)
						if on then
							local d = (Vector2.new(v.X, v.Y) - center).Magnitude
							local isLock = sticky and part == lockedPart
							if d < (isLock and fov * 1.6 or fov) then
								local score = d
								if tmode == 2 then score = d3 elseif tmode == 3 then score = i.hum.Health end
								if isLock then score = -1 end
								if score < bestScore and (not S.aimWall or Workspace:Raycast(origin, pos - origin, rp) == nil) then
									bestScore = score; best = part
								end
							end
						end
					end
				end
			end
		end
	end
	lockedPart = sticky and best or nil
	if best then
		local pos = best.Position + Vector3.new(0, S.aimYOff, 0)
		if S.aimPredOn then pos = pos + best.AssemblyLinearVelocity * S.aimPred end
		cam.CFrame = cam.CFrame:Lerp(CFrame.new(origin, pos), math.clamp(S.aimSmooth / 100, 0.01, 1))
		if S.aimLine and HAS_DRAW and not HIDE.on then
			if not aimLineD then aimLineD = Drawing.new("Line"); aimLineD.Thickness = 1.5; aimLineD.Visible = false end
			local sp = cam:WorldToViewportPoint(pos)
			P(aimLineD, "From", center); P(aimLineD, "To", Vector2.new(sp.X, sp.Y))
			P(aimLineD, "Color", col(S.aimFovColor)); P(aimLineD, "Visible", sp.Z > 0)
		end
	elseif aimLineD then
		P(aimLineD, "Visible", false)
	end
end

---------------------------------------------------------------- TRIGGER / AUTOCLIQUE / REACH
local lastTrig, lastClick = 0, 0
local rpTrig = RaycastParams.new()
rpTrig.FilterType = Enum.RaycastFilterType.Exclude

local function trigStep(cam, now)
	if not S.trigOn or now - lastTrig < S.trigDelay then return end
	local ch = LP.Character
	local tool = ch and ch:FindFirstChildOfClass("Tool")
	if not tool then return end
	local c = screenCenter(cam)
	local ray = cam:ViewportPointToRay(c.X, c.Y)
	rpTrig.FilterDescendantsInstances = {ch}
	local res = Workspace:Raycast(ray.Origin, ray.Direction * S.aimDist, rpTrig)
	if not res then return end
	local m = res.Instance:FindFirstAncestorOfClass("Model")
	local p = m and Players:GetPlayerFromCharacter(m)
	if p and isEnemy(p, S.aimTeam) and live(p) then
		lastTrig = now
		pcall(tool.Activate, tool)
	end
end

local function clickStep(now)
	if not S.clickOn or now - lastClick < S.clickRate then return end
	local tool = hasTool()
	if tool then
		lastClick = now
		pcall(tool.Activate, tool)
	end
end

local reachH
local function reachStep()
	local tool = hasTool()
	local h = tool and tool:FindFirstChild("Handle")
	if reachH and reachH ~= h then restore(reachH); reachH = nil end
	if S.reachOn and h and h:IsA("BasePart") then
		local s = S.reachSize
		expand(h, Vector3.new(s, s, s), 1, nil)
		reachH = h
	elseif reachH then
		restore(reachH); reachH = nil
	end
end

---------------------------------------------------------------- ESP (objetos só quando usados)

local function obj(o, key, cls, props)
	local d = o[key]
	if not d then
		d = Drawing.new(cls)
		for k, v in pairs(props) do d[k] = v end
		d.Visible = false
		o[key] = d
		o.list[#o.list + 1] = d
	end
	return d
end
local function off1(o, k)
	local d = o[k]
	if d then P(d, "Visible", false) end
end
local function hideAll(o)
	if o.shown then
		o.shown = false
		for _, d in ipairs(o.list) do P(d, "Visible", false) end
	end
end
local function txt(o, key, text, size, color, pos)
	local d = obj(o, key, "Text", {Center = true, Outline = true, Font = 2})
	P(d, "Text", text); P(d, "Size", size); P(d, "Color", color); P(d, "Position", pos); P(d, "Visible", true)
end

local R15 = {
	{"Head", "UpperTorso"}, {"UpperTorso", "LowerTorso"},
	{"UpperTorso", "LeftUpperArm"}, {"LeftUpperArm", "LeftLowerArm"}, {"LeftLowerArm", "LeftHand"},
	{"UpperTorso", "RightUpperArm"}, {"RightUpperArm", "RightLowerArm"}, {"RightLowerArm", "RightHand"},
	{"LowerTorso", "LeftUpperLeg"}, {"LeftUpperLeg", "LeftLowerLeg"}, {"LeftLowerLeg", "LeftFoot"},
	{"LowerTorso", "RightUpperLeg"}, {"RightUpperLeg", "RightLowerLeg"}, {"RightLowerLeg", "RightFoot"},
}
local R6 = {
	{"Head", "Torso"}, {"Torso", "Left Arm"}, {"Torso", "Right Arm"},
	{"Torso", "Left Leg"}, {"Torso", "Right Leg"},
}

local function updateChams(p, i, on, color)
	local hl = highlights[p]
	if on and S.espChams then
		if not hl or not hl.Parent then
			hl = Instance.new("Highlight")
			hl.DepthMode = Enum.HighlightDepthMode.AlwaysOnTop
			hl.OutlineColor = WHITE
			hl.Parent = holder
			highlights[p] = hl
		end
		P(hl, "Adornee", i.c); P(hl, "FillColor", color); P(hl, "FillTransparency", S.espChamsFill)
	elseif hl then
		hl:Destroy(); highlights[p] = nil
	end
end

local function drawPlayer(o, p, i, cam, vp, center, color, dist)
	local root, hum, c = i.root, i.hum, i.c
	local rpos = root.Position
	local rv, on = cam:WorldToViewportPoint(rpos)
	if not on then
		hideAll(o)
		if S.espArrow then
			local pos = Vector2.new(rv.X, rv.Y)
			if rv.Z < 0 then pos = center * 2 - pos end
			local dir = pos - center
			if dir.Magnitude > 1 then
				dir = dir.Unit
				local base = center + dir * S.espArrowR
				local perp = Vector2.new(-dir.Y, dir.X)
				local a = obj(o, "arrow", "Triangle", {Filled = true})
				P(a, "PointA", base + dir * 14); P(a, "PointB", base + perp * 9); P(a, "PointC", base - perp * 9)
				P(a, "Color", color); P(a, "Visible", true)
				o.shown = true
			end
		end
		return
	end
	off1(o, "arrow")
	o.shown = true

	local top = cam:WorldToViewportPoint(rpos + Vector3.new(0, 2.7, 0))
	local bot = cam:WorldToViewportPoint(rpos - Vector3.new(0, 3.1, 0))
	local h = math.abs(top.Y - bot.Y)
	local w = h * 0.55
	local x, y = rv.X - w / 2, math.min(top.Y, bot.Y)
	local pos, size = Vector2.new(x, y), Vector2.new(w, h)

	if S.espFill then
		local d = obj(o, "fill", "Square", {Filled = true})
		P(d, "Position", pos); P(d, "Size", size); P(d, "Color", color); P(d, "Transparency", S.espFillOp); P(d, "Visible", true)
	else off1(o, "fill") end

	if S.espBox and S.espBoxStyle == 1 then
		local bo = obj(o, "boxOut", "Square", {Filled = false, Thickness = 3, Color = BLACK})
		P(bo, "Position", pos); P(bo, "Size", size); P(bo, "Visible", true)
		local b = obj(o, "box", "Square", {Filled = false, Thickness = 1})
		P(b, "Position", pos); P(b, "Size", size); P(b, "Color", color); P(b, "Visible", true)
	else off1(o, "boxOut"); off1(o, "box") end

	if S.espBox and S.espBoxStyle == 2 then
		local len = math.min(w, h) * 0.3
		local x2, y2 = x + w, y + h
		local pts = {
			x, y, x + len, y,   x, y, x, y + len,
			x2, y, x2 - len, y,   x2, y, x2, y + len,
			x, y2, x + len, y2,   x, y2, x, y2 - len,
			x2, y2, x2 - len, y2,   x2, y2, x2, y2 - len,
		}
		for k = 1, 8 do
			local l = obj(o, "c" .. k, "Line", {Thickness = 2})
			local b = (k - 1) * 4
			P(l, "From", Vector2.new(pts[b + 1], pts[b + 2])); P(l, "To", Vector2.new(pts[b + 3], pts[b + 4]))
			P(l, "Color", color); P(l, "Visible", true)
		end
		o.cornMade = true
	elseif o.cornMade then
		for k = 1, 8 do off1(o, "c" .. k) end
		o.cornMade = false
	end

	local ts = S.espTextSize
	if S.espName then txt(o, "name", (S.espNameMode == 2 and p.Name) or (S.espNameMode == 3 and (p.DisplayName .. " (@" .. p.Name .. ")")) or p.DisplayName, ts, color, Vector2.new(rv.X, y - ts - 3)) else off1(o, "name") end
	local yy = y + h + 2
	if S.espDist then
		local ds = math.floor(dist)
		if o.ld ~= ds then o.ld = ds; o.dtxt = "[" .. ds .. "m]" end
		txt(o, "dist", o.dtxt, ts, WHITE, Vector2.new(rv.X, yy))
		yy = yy + ts + 1
	else off1(o, "dist") end
	if S.espWeapon then
		local tool = c:FindFirstChildOfClass("Tool")
		txt(o, "weapon", tool and tool.Name or "—", ts, Color3.fromRGB(200, 200, 200), Vector2.new(rv.X, yy))
	else off1(o, "weapon") end

	if S.espHealth then
		local pct = math.clamp(hum.Health / math.max(hum.MaxHealth, 1), 0, 1)
		local hc = RED:Lerp(WHITE, pct)
		local bg = obj(o, "hpBg", "Square", {Filled = true, Color = BLACK})
		P(bg, "Position", Vector2.new(x - 7, y - 1)); P(bg, "Size", Vector2.new(5, h + 2)); P(bg, "Visible", true)
		local hp = obj(o, "hp", "Square", {Filled = true})
		P(hp, "Position", Vector2.new(x - 6, y + h * (1 - pct))); P(hp, "Size", Vector2.new(3, h * pct))
		P(hp, "Color", hc); P(hp, "Visible", true)
		txt(o, "hpTxt", tostring(math.floor(hum.Health)), math.max(ts - 2, 9), hc, Vector2.new(x - 20, y + h * (1 - pct) - 5))
	else off1(o, "hpBg"); off1(o, "hp"); off1(o, "hpTxt") end

	if S.espTracer then
		local from
		if S.espTracerFrom == 1 then from = Vector2.new(center.X, vp.Y)
		elseif S.espTracerFrom == 2 then from = center
		else from = Vector2.new(center.X, 0) end
		local t = obj(o, "tracer", "Line", {Thickness = 1})
		P(t, "From", from); P(t, "To", Vector2.new(rv.X, y + h)); P(t, "Color", color); P(t, "Visible", true)
	else off1(o, "tracer") end

	if S.espHead and i.head then
		local hp = cam:WorldToViewportPoint(i.head.Position)
		local d = obj(o, "headDot", "Circle", {Thickness = 1, NumSides = 20, Filled = false})
		P(d, "Position", Vector2.new(hp.X, hp.Y)); P(d, "Radius", math.max(h * 0.08, 2)); P(d, "Color", color); P(d, "Visible", true)
	else off1(o, "headDot") end

	if S.espSkeleton then
		if not i.skel then
			local list = (i.torso and i.torso.Name == "UpperTorso") and R15 or R6
			i.skel = {}
			for _, pair in ipairs(list) do
				local a, b = c:FindFirstChild(pair[1]), c:FindFirstChild(pair[2])
				if a and b then i.skel[#i.skel + 1] = {a, b} end
			end
		end
		for k, pr in ipairs(i.skel) do
			local l = obj(o, "s" .. k, "Line", {Thickness = 1})
			local pa = cam:WorldToViewportPoint(pr[1].Position)
			local pb = cam:WorldToViewportPoint(pr[2].Position)
			if pa.Z > 0 and pb.Z > 0 then
				P(l, "From", Vector2.new(pa.X, pa.Y)); P(l, "To", Vector2.new(pb.X, pb.Y))
				P(l, "Color", color); P(l, "Visible", true)
			else P(l, "Visible", false) end
		end
		o.skelMade = #i.skel
	elseif o.skelMade then
		for k = 1, o.skelMade do off1(o, "s" .. k) end
		o.skelMade = nil
	end
end

local espWasOn, lastEsp = false, 0
local function espStep(cam, now)
	if not S.espOn or HIDE.on then
		if espWasOn then
			espWasOn = false
			for _, o in pairs(espObjs) do hideAll(o) end
			for p, hl in pairs(highlights) do hl:Destroy(); highlights[p] = nil end
		end
		return
	end
	espWasOn = true
	if now - lastEsp < 1 / S.espFps - 0.002 then return end
	lastEsp = now

	local vp = cam.ViewportSize
	local center = vp / 2
	local camPos = cam.CFrame.Position
	for _, p in ipairs(plist) do
		local i = live(p)
		local show = i ~= nil and isEnemy(p, S.espTeam)
		local dist = 0
		if show then
			dist = (i.root.Position - camPos).Magnitude
			if dist > S.espMaxDist then show = false end
		end
		if show then
			local color = (S.espTeamColor and p.Team) and p.TeamColor.Color or col(S.espColor)
			if HAS_DRAW then
				local o = espObjs[p]
				if not o then o = {list = {}}; espObjs[p] = o end
				drawPlayer(o, p, i, cam, vp, center, color, dist)
			end
			updateChams(p, i, true, color)
		else
			local o = espObjs[p]
			if o then hideAll(o) end
			if highlights[p] then updateChams(p, i, false) end
		end
	end
end

---------------------------------------------------------------- MOVIMENTO (fly, speed, jump, etc.)
local flyBV, flyBG
local flyUp, flyDown = false, false
local wsApplied, jpApplied, gravApplied, fovApplied = false, false, false, false
local origWS, origJP
local origGrav = Workspace.Gravity
local lpParts = {}

local function flyClean()
	if flyBV then flyBV:Destroy(); flyBV = nil end
	if flyBG then flyBG:Destroy(); flyBG = nil end
	local ch = LP.Character
	local h = ch and ch:FindFirstChildOfClass("Humanoid")
	if h then h.PlatformStand = false end
end

local function cacheLP(ch)
	lpParts = {}
	for _, v in ipairs(ch:GetDescendants()) do
		if v:IsA("BasePart") then lpParts[#lpParts + 1] = v end
	end
	track(ch.DescendantAdded:Connect(function(v)
		if v:IsA("BasePart") then lpParts[#lpParts + 1] = v end
	end))
end
if LP.Character then cacheLP(LP.Character) end
track(LP.CharacterAdded:Connect(cacheLP))

local function movStep(dt)
	if S.gravOn then
		Workspace.Gravity = S.gravity; gravApplied = true
	elseif gravApplied then
		Workspace.Gravity = origGrav; gravApplied = false
	end

	if not (S.flyOn or S.speedOn or S.jumpOn or S.spinOn or S.bhop or S.orbitOn or S.followOn or S.nofall or TR.nfApplied or flyBV or wsApplied or jpApplied) then return end
	local char = LP.Character
	if not char then return end
	local hum = char:FindFirstChildOfClass("Humanoid")
	local root = char:FindFirstChild("HumanoidRootPart")
	if not hum or not root then return end
	local cam = getCam()

	if S.flyOn then
		if not flyBV or flyBV.Parent ~= root then
			flyClean()
			flyBV = new("BodyVelocity", {MaxForce = Vector3.new(9e9, 9e9, 9e9), Velocity = Vector3.zero}, root)
			flyBG = new("BodyGyro", {MaxTorque = Vector3.new(9e9, 9e9, 9e9), P = 9e4}, root)
		end
		hum.PlatformStand = true
		local md = hum.MoveDirection
		local look, right = cam.CFrame.LookVector, cam.CFrame.RightVector
		local fl = Vector3.new(look.X, 0, look.Z)
		local fr = Vector3.new(right.X, 0, right.Z)
		fl = fl.Magnitude > 0 and fl.Unit or Vector3.zero
		fr = fr.Magnitude > 0 and fr.Unit or Vector3.zero
		local vel = look * md:Dot(fl) + right * md:Dot(fr)
		local up = flyUp or UIS:IsKeyDown(Enum.KeyCode.Space)
		local down = flyDown or UIS:IsKeyDown(Enum.KeyCode.LeftControl)
		vel = vel + Vector3.new(0, (up and 1 or 0) - (down and 1 or 0), 0)
		flyBV.Velocity = vel * S.flySpeed
		flyBG.CFrame = cam.CFrame
	elseif flyBV then
		flyClean()
	end

	if S.speedOn and not S.flyOn and S.speedMode ~= 3 then
		local md = hum.MoveDirection
		if md.Magnitude > 0 then
			if S.speedMode == 1 then
				local v = root.AssemblyLinearVelocity
				root.AssemblyLinearVelocity = Vector3.new(md.X * S.speed, v.Y, md.Z * S.speed)
			else
				root.CFrame = root.CFrame + md * S.speed * dt
			end
		end
	end
	if S.speedOn and S.speedMode == 3 then
		if not wsApplied then origWS = hum.WalkSpeed; wsApplied = true end
		P(hum, "WalkSpeed", S.speed)
	elseif wsApplied then
		hum.WalkSpeed = origWS or 16; wsApplied = false
	end

	if S.jumpOn then
		if not jpApplied then origJP = hum.JumpPower; jpApplied = true end
		hum.UseJumpPower = true
		P(hum, "JumpPower", S.jump)
	elseif jpApplied then
		hum.JumpPower = origJP or 50; jpApplied = false
	end

	if S.spinOn and not S.flyOn then
		root.CFrame = root.CFrame * CFrame.Angles(0, math.rad(S.spinSpeed * dt), 0)
	end

	if S.bhop and hum.MoveDirection.Magnitude > 0 and hum.FloorMaterial ~= Enum.Material.Air
		and (UIS:IsKeyDown(Enum.KeyCode.Space) or not UIS.KeyboardEnabled) then
		hum:ChangeState(Enum.HumanoidStateType.Jumping)
	end

	if (S.nofall and TR.nfHum ~= hum) or (not S.nofall and TR.nfApplied) then
		TR.nfHum = S.nofall and hum or nil
		TR.nfApplied = S.nofall
		pcall(function()
			hum:SetStateEnabled(Enum.HumanoidStateType.FallingDown, not S.nofall)
			hum:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, not S.nofall)
		end)
	end

	if (S.orbitOn or S.followOn) and not S.flyOn then
		local tp = Players:FindFirstChild(S.tpName)
		local tr = tp and tp.Character and tp.Character:FindFirstChild("HumanoidRootPart")
		if tr then
			if S.orbitOn then
				TR.orbit = TR.orbit + dt * S.orbitSpeed
				local off = Vector3.new(math.cos(TR.orbit), 0, math.sin(TR.orbit)) * S.orbitDist
				root.CFrame = CFrame.new(tr.Position + off, tr.Position)
			else
				root.CFrame = root.CFrame:Lerp(tr.CFrame * CFrame.new(0, 0, S.followDist), math.clamp(dt * 8, 0, 1))
			end
		end
	end
end

track(RunService.Stepped:Connect(function()
	if S.noclip then
		for _, v in ipairs(lpParts) do
			if v.Parent and v.CanCollide then v.CanCollide = false end
		end
	end
end))
track(UIS.JumpRequest:Connect(function()
	if S.infJump then
		local ch = LP.Character
		local h = ch and ch:FindFirstChildOfClass("Humanoid")
		if h then h:ChangeState(Enum.HumanoidStateType.Jumping) end
	end
end))
track(LP.Idled:Connect(function()
	if S.afk then
		pcall(function()
			VirtualUser:CaptureController()
			VirtualUser:ClickButton2(Vector2.new())
		end)
	end
end))

---------------------------------------------------------------- JANELA PRINCIPAL
local uiScale = math.clamp(math.min(getCam().ViewportSize.X / 720, getCam().ViewportSize.Y / 460), 0.5, 1.15)
local WIN_W, WIN_H = 700, 430

local win = new("Frame", {
	Name = "W", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5),
	Size = UDim2.fromOffset(WIN_W, WIN_H), BackgroundColor3 = C.bg, BorderSizePixel = 0,
}, gui)
corner(win, 16)
stroke(win, C.line, 1)
local winScale = new("UIScale", {Scale = uiScale}, win)

local top = new("Frame", {Size = UDim2.new(1, 0, 0, 56), BackgroundColor3 = C.panel, BorderSizePixel = 0, Active = true}, win)
corner(top, 16)
new("Frame", {Size = UDim2.new(1, 0, 0, 16), Position = UDim2.new(0, 0, 1, -16), BackgroundColor3 = C.panel, BorderSizePixel = 0}, top)
local accent = new("Frame", {Size = UDim2.new(1, 0, 0, 2), Position = UDim2.fromOffset(0, 56), BackgroundColor3 = C.red, BorderSizePixel = 0}, win)
new("UIGradient", {Color = ColorSequence.new({
	ColorSequenceKeypoint.new(0, C.redDark), ColorSequenceKeypoint.new(0.5, RED), ColorSequenceKeypoint.new(1, C.redDark),
})}, accent)

local logo = logoImage("ImageLabel", {Size = UDim2.fromOffset(42, 42), Position = UDim2.fromOffset(12, 7)}, top)
if not logo then
	logo = tl(top, {
		Text = "X", Size = UDim2.fromOffset(34, 34), Position = UDim2.fromOffset(14, 11), BackgroundTransparency = 0,
		BackgroundColor3 = C.red, TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 20,
	})
	corner(logo, 9)
end
tl(top, {Text = "XIT DA FACÇÃO", Size = UDim2.fromOffset(220, 20), Position = UDim2.fromOffset(62, 9), TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 16, TextXAlignment = Enum.TextXAlignment.Left})
local verLbl = tl(top, {Text = "TFJ  •  MEGA UPDATE  •  v6.0", Size = UDim2.fromOffset(220, 14), Position = UDim2.fromOffset(62, 30), TextColor3 = C.red, Font = Enum.Font.GothamBold, TextSize = 9, TextXAlignment = Enum.TextXAlignment.Left})

-- faixa de status sempre visível: FPS, ping, jogadores
local statusStrip = new("Frame", {Size = UDim2.fromOffset(238, 24), Position = UDim2.fromOffset(62, 46), BackgroundColor3 = C.row, BorderSizePixel = 0}, top)
corner(statusStrip, 7)
local fpsTop = tl(statusStrip, {Text = "FPS --", Size = UDim2.fromOffset(74, 24), Position = UDim2.fromOffset(8, 0), TextColor3 = C.good, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left})
local pingTop = tl(statusStrip, {Text = "PING --", Size = UDim2.fromOffset(80, 24), Position = UDim2.fromOffset(82, 0), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left})
local plrTop = tl(statusStrip, {Text = "PLAYERS --", Size = UDim2.fromOffset(90, 24), Position = UDim2.fromOffset(158, 0), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left})

local searchFrame = new("Frame", {Size = UDim2.fromOffset(170, 30), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -168, 0, 28), BackgroundColor3 = C.row, BorderSizePixel = 0}, top)
corner(searchFrame, 9)
local searchBox = new("TextBox", {
	Size = UDim2.new(1, -20, 1, 0), Position = UDim2.fromOffset(10, 0), BackgroundTransparency = 1, Text = "",
	PlaceholderText = "🔎 Buscar função...", PlaceholderColor3 = C.dim, TextColor3 = WHITE, Font = Enum.Font.GothamMedium,
	TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, ClearTextOnFocus = false,
}, searchFrame)

local function topBtn(txtv, xoff, w, bg)
	local b = new("TextButton", {
		Text = txtv, Size = UDim2.fromOffset(w, 28), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, xoff, 0, 28),
		BackgroundColor3 = bg, TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = w > 40 and 10 or 14, AutoButtonColor = false,
	}, top)
	corner(b, 8)
	b.MouseEnter:Connect(function() tw(b, {BackgroundColor3 = C.red}) end)
	b.MouseLeave:Connect(function() tw(b, {BackgroundColor3 = bg}) end)
	return b
end
local closeBtn = topBtn("✕", -10, 32, C.redDark)
local minBtn = topBtn("—", -48, 32, C.row)
local panicBtn = topBtn("⛔ PÂNICO", -88, 72, C.redDark)

local function draggable(handle, target, onTap)
	local drag, startPos, base, startInput, moved = false, nil, nil, nil, 0
	local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
	track(handle.InputBegan:Connect(function(i)
		if isPress(i) then drag = true; moved = 0; startPos = i.Position; base = target.Position; startInput = i end
	end))
	track(UIS.InputChanged:Connect(function(i)
		if not drag then return end
		local mv = i.UserInputType == Enum.UserInputType.MouseMovement
		local tc = i.UserInputType == Enum.UserInputType.Touch and i == startInput
		if mv or tc then
			local d = i.Position - startPos
			moved = math.max(moved, math.sqrt(d.X * d.X + d.Y * d.Y))
			target.Position = UDim2.new(base.X.Scale, base.X.Offset + d.X, base.Y.Scale, base.Y.Offset + d.Y)
		end
	end))
	track(UIS.InputEnded:Connect(function(i)
		if drag and isPress(i) and (i.UserInputType == Enum.UserInputType.MouseButton1 or i == startInput) then
			drag = false
			if moved < 6 and onTap then onTap() end
		end
	end))
end
draggable(top, win)

local float = logoImage("ImageButton", {
	Size = UDim2.fromOffset(54, 54), Position = UDim2.new(0, 14, 0.5, -27), AutoButtonColor = false,
}, gui)
if not float then
	float = new("TextButton", {
		Text = "X", Size = UDim2.fromOffset(46, 46), Position = UDim2.new(0, 14, 0.5, -23),
		BackgroundColor3 = C.bg, TextColor3 = C.red, Font = Enum.Font.GothamBlack, TextSize = 22, AutoButtonColor = false,
	}, gui)
	corner(float, 23)
	stroke(float, C.red, 2)
end
draggable(float, float, function() win.Visible = not win.Visible end)
minBtn.Activated:Connect(function() win.Visible = false end)
track(UIS.InputBegan:Connect(function(i, gp)
	if gp then return end
	if i.KeyCode == Enum.KeyCode.Insert or i.KeyCode.Name == S.menuKey then win.Visible = not win.Visible end
end))

local flyBtns = new("Frame", {Size = UDim2.fromOffset(56, 120), Position = UDim2.new(1, -76, 0.5, -60), BackgroundTransparency = 1, Visible = false}, gui)
local function holdBtn(lbl, y, setter)
	local b = new("TextButton", {
		Text = lbl, Size = UDim2.fromOffset(56, 56), Position = UDim2.fromOffset(0, y), BackgroundColor3 = C.bg,
		TextColor3 = C.red, Font = Enum.Font.GothamBlack, TextSize = 13, AutoButtonColor = false,
	}, flyBtns)
	corner(b, 28)
	stroke(b, C.red, 2)
	local function press(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
	track(b.InputBegan:Connect(function(i) if press(i) then setter(true); tw(b, {BackgroundColor3 = C.redDark}, 0.08) end end))
	track(b.InputEnded:Connect(function(i) if press(i) then setter(false); tw(b, {BackgroundColor3 = C.bg}, 0.08) end end))
end
holdBtn("SOBE", 0, function(v) flyUp = v end)
holdBtn("DESCE", 64, function(v) flyDown = v end)

---------------------------------------------------------------- SIDEBAR
local sidebar = new("Frame", {Position = UDim2.fromOffset(10, 66), Size = UDim2.new(0, 168, 1, -76), BackgroundColor3 = C.panel, BorderSizePixel = 0}, win)
corner(sidebar, 13)
stroke(sidebar, C.line, 1)

local profile = new("Frame", {Position = UDim2.fromOffset(8, 8), Size = UDim2.new(1, -16, 0, 54), BackgroundColor3 = C.row, BorderSizePixel = 0}, sidebar)
corner(profile, 10)
local avatar = new("ImageLabel", {
	Position = UDim2.fromOffset(8, 8), Size = UDim2.fromOffset(38, 38), BackgroundColor3 = C.panel, BorderSizePixel = 0,
	Image = "", ScaleType = Enum.ScaleType.Crop,
}, profile)
corner(avatar, 19)
stroke(avatar, C.red, 1.5)
tl(profile, {Text = LP.Name, Position = UDim2.fromOffset(54, 8), Size = UDim2.new(1, -60, 0, 16), TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd})
tl(profile, {Text = (LP.DisplayName ~= LP.Name) and LP.DisplayName or "Jogador", Position = UDim2.fromOffset(54, 28), Size = UDim2.new(1, -60, 0, 14), TextColor3 = C.dim, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd})
task.spawn(function()
	local ok, img = pcall(function()
		return Players:GetUserThumbnailAsync(LP.UserId, Enum.ThumbnailType.HeadShot, Enum.ThumbnailSize.Size100x100)
	end)
	if ok and img and avatar.Parent then avatar.Image = img end
end)

local tabList = new("ScrollingFrame", {
	Position = UDim2.fromOffset(0, 70), Size = UDim2.new(1, 0, 1, -122), BackgroundTransparency = 1, BorderSizePixel = 0,
	ScrollBarThickness = 0, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y,
}, sidebar)
new("UIListLayout", {Padding = UDim.new(0, 3), SortOrder = Enum.SortOrder.LayoutOrder}, tabList)
new("UIPadding", {PaddingTop = UDim.new(0, 4), PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8)}, tabList)

new("Frame", {Size = UDim2.new(1, -16, 0, 1), Position = UDim2.new(0, 8, 1, -48), BackgroundColor3 = C.line, BorderSizePixel = 0}, sidebar)
local fpsLbl = tl(sidebar, {Text = "FPS 60", Size = UDim2.new(1, -16, 0, 16), Position = UDim2.new(0, 8, 1, -44), TextColor3 = C.red, Font = Enum.Font.GothamBold, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left})
tl(sidebar, {Text = "made by nexus", Size = UDim2.new(1, -16, 0, 16), Position = UDim2.new(0, 8, 1, -26), TextColor3 = C.dim, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left})

local pageHolder = new("Frame", {Position = UDim2.fromOffset(188, 66), Size = UDim2.new(1, -198, 1, -76), BackgroundTransparency = 1, ClipsDescendants = true}, win)

---------------------------------------------------------------- NOTIFICAÇÕES
local toasts = new("Frame", {Name = "T", AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 12), Size = UDim2.fromOffset(260, 160), BackgroundTransparency = 1}, gui)
new("UIListLayout", {Padding = UDim.new(0, 6), HorizontalAlignment = Enum.HorizontalAlignment.Center, SortOrder = Enum.SortOrder.LayoutOrder}, toasts)
local toastN = 0
local function notify(text, good)
	if not S.notif then return end
	toastN = toastN + 1
	local kids = toasts:GetChildren()
	local count = 0
	for _, k in ipairs(kids) do if k:IsA("TextLabel") then count = count + 1 end end
	if count >= 4 then return end
	local t = tl(toasts, {
		Text = text, Size = UDim2.fromOffset(240, 30), BackgroundTransparency = 0.08, BackgroundColor3 = C.panel,
		TextColor3 = good == false and C.dim or WHITE, Font = Enum.Font.GothamMedium, TextSize = 12, LayoutOrder = toastN,
	})
	corner(t, 9)
	stroke(t, good == false and C.line or C.red, 1)
	task.delay(1.7, function()
		if t.Parent then
			tw(t, {BackgroundTransparency = 1, TextTransparency = 1}, 0.25)
			task.wait(0.3)
			t:Destroy()
		end
	end)
end

---------------------------------------------------------------- ABAS E COMPONENTES
local pages, tabBtns, builders, built, refresh = {}, {}, {}, {}, {}
local curPage, activePage
local navOrder, lastGroup = 0, nil

local function nextOrder(o)
	local n = (o:GetAttribute("n") or 0) + 1
	o:SetAttribute("n", n)
	return n
end

local function newPage(title, desc)
	local sf = new("ScrollingFrame", {
		Size = UDim2.fromScale(1, 1), BackgroundTransparency = 1, BorderSizePixel = 0, ScrollBarThickness = 3,
		ScrollBarImageColor3 = C.red, CanvasSize = UDim2.new(), AutomaticCanvasSize = Enum.AutomaticSize.Y, Visible = false,
	}, pageHolder)
	new("UIListLayout", {Padding = UDim.new(0, 8), SortOrder = Enum.SortOrder.LayoutOrder}, sf)
	new("UIPadding", {PaddingRight = UDim.new(0, 6), PaddingBottom = UDim.new(0, 8)}, sf)
	local hd = new("Frame", {Size = UDim2.new(1, -6, 0, 44), BackgroundTransparency = 1, LayoutOrder = 0}, sf)
	tl(hd, {Text = title, Size = UDim2.new(1, 0, 0, 24), TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 19, TextXAlignment = Enum.TextXAlignment.Left})
	tl(hd, {Text = desc, Size = UDim2.new(1, 0, 0, 16), Position = UDim2.fromOffset(0, 24), TextColor3 = C.dim, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left})
	return sf
end

local function applySearch(q, pg)
	pg = pg or activePage
	if not pg then return end
	q = (q or ""):lower()
	for _, f in ipairs(pg:GetChildren()) do
		if f:GetAttribute("card") then
			local body = f:FindFirstChild("Body")
			local hit = q == "" or tostring(f:GetAttribute("title")):find(q, 1, true) ~= nil
			local any = hit
			if body then
				for _, r in ipairs(body:GetChildren()) do
					local sn = r:GetAttribute("sn")
					if sn then
						local v = hit or sn:find(q, 1, true) ~= nil
						r.Visible = v
						if v then any = true end
					end
				end
				if q ~= "" and any then body.Visible = true end
			end
			f.Visible = any
		end
	end
end
searchBox:GetPropertyChangedSignal("Text"):Connect(function() applySearch(searchBox.Text) end)

local function selectTab(name)
	if builders[name] and not built[name] then
		built[name] = true
		curPage = pages[name]
		local ok, err = pcall(builders[name])
		if not ok then warn("[XIT] aba " .. name .. ": " .. tostring(err)) end
	end
	if activePage then applySearch("", activePage) end
	if searchBox.Text ~= "" then searchBox.Text = "" end
	activePage = pages[name]
	for n, pg in pairs(pages) do pg.Visible = (n == name) end
	for n, b in pairs(tabBtns) do
		local a = (n == name)
		tw(b, {BackgroundTransparency = a and 0 or 1, BackgroundColor3 = a and C.redSoft or C.row, TextColor3 = a and WHITE or C.dim})
		b.Ind.Visible = a
	end
end

local function makeTab(name, icon, group, builder, title, desc)
	if group ~= lastGroup then
		lastGroup = group
		navOrder = navOrder + 1
		tl(tabList, {Text = group, Size = UDim2.new(1, 0, 0, 20), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 9, TextXAlignment = Enum.TextXAlignment.Left, LayoutOrder = navOrder})
	end
	navOrder = navOrder + 1
	local b = new("TextButton", {
		Text = icon .. "  " .. name, Size = UDim2.new(1, 0, 0, 34), BackgroundColor3 = C.row, BackgroundTransparency = 1, TextColor3 = C.dim,
		Font = Enum.Font.GothamBold, TextSize = 12, AutoButtonColor = false, LayoutOrder = navOrder,
		TextXAlignment = Enum.TextXAlignment.Left,
	}, tabList)
	corner(b, 8)
	new("UIPadding", {PaddingLeft = UDim.new(0, 14)}, b)
	local ind = new("Frame", {Name = "Ind", Size = UDim2.new(0, 3, 0.5, 0), Position = UDim2.new(0, -10, 0.25, 0), BackgroundColor3 = C.red, BorderSizePixel = 0, Visible = false}, b)
	corner(ind, 2)
	b.MouseEnter:Connect(function() if activePage ~= pages[name] then tw(b, {BackgroundTransparency = 0, BackgroundColor3 = C.row}, 0.1) end end)
	b.MouseLeave:Connect(function() if activePage ~= pages[name] then tw(b, {BackgroundTransparency = 1}, 0.1) end end)
	b.Activated:Connect(function() selectTab(name) end)
	tabBtns[name] = b
	pages[name] = newPage(title, desc)
	builders[name] = builder
end

local function card(title)
	local f = new("Frame", {
		Size = UDim2.new(1, -6, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundColor3 = C.card,
		BorderSizePixel = 0, LayoutOrder = nextOrder(curPage),
	}, curPage)
	f:SetAttribute("card", true)
	f:SetAttribute("title", title:lower())
	corner(f, 11)
	stroke(f, C.line, 1)
	new("UIListLayout", {SortOrder = Enum.SortOrder.LayoutOrder}, f)
	local hd = new("TextButton", {Text = "", Size = UDim2.new(1, 0, 0, 38), BackgroundTransparency = 1, LayoutOrder = 0, AutoButtonColor = false}, f)
	local bar = new("Frame", {Size = UDim2.fromOffset(3, 15), Position = UDim2.fromOffset(13, 11.5), BackgroundColor3 = C.red, BorderSizePixel = 0}, hd)
	corner(bar, 2)
	tl(hd, {Text = title, Size = UDim2.new(1, -62, 1, 0), Position = UDim2.fromOffset(25, 0), TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 12.5, TextXAlignment = Enum.TextXAlignment.Left})
	local chev = tl(hd, {Text = "−", Size = UDim2.fromOffset(32, 38), Position = UDim2.new(1, -38, 0, 0), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 18})
	local body = new("Frame", {Name = "Body", Size = UDim2.new(1, 0, 0, 0), AutomaticSize = Enum.AutomaticSize.Y, BackgroundTransparency = 1, LayoutOrder = 1}, f)
	new("UIListLayout", {Padding = UDim.new(0, 6), SortOrder = Enum.SortOrder.LayoutOrder}, body)
	new("UIPadding", {PaddingLeft = UDim.new(0, 8), PaddingRight = UDim.new(0, 8), PaddingBottom = UDim.new(0, 10)}, body)
	hd.Activated:Connect(function()
		body.Visible = not body.Visible
		chev.Text = body.Visible and "−" or "+"
	end)
	return body
end

local function row(parent, h, cls, name)
	local f = new(cls or "Frame", {Size = UDim2.new(1, 0, 0, h or 36), BackgroundColor3 = C.row, BorderSizePixel = 0, LayoutOrder = nextOrder(parent)}, parent)
	if cls == "TextButton" then f.Text = ""; f.AutoButtonColor = false end
	corner(f, 8)
	if name then f:SetAttribute("sn", name:lower()) end
	return f
end
local function label(parent, text, w)
	return tl(parent, {
		Text = text, Size = UDim2.new(1, w or -70, 1, 0), Position = UDim2.fromOffset(12, 0), TextColor3 = C.text,
		Font = Enum.Font.GothamMedium, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd,
	})
end

local function toggle(parent, name, key, cb)
	local f = row(parent, 36, "TextButton", name)
	label(f, name)
	local sw = new("Frame", {Size = UDim2.fromOffset(40, 20), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), BackgroundColor3 = C.off, BorderSizePixel = 0}, f)
	corner(sw, 10)
	local knob = new("Frame", {Size = UDim2.fromOffset(16, 16), Position = UDim2.fromOffset(2, 2), BackgroundColor3 = WHITE, BorderSizePixel = 0}, sw)
	corner(knob, 8)
	local function render(anim)
		local on = S[key]
		local g1 = {BackgroundColor3 = on and C.red or C.off}
		local g2 = {Position = on and UDim2.fromOffset(22, 2) or UDim2.fromOffset(2, 2)}
		if anim then tw(sw, g1); tw(knob, g2) else sw.BackgroundColor3 = g1.BackgroundColor3; knob.Position = g2.Position end
	end
	render(false)
	refresh[key] = function() render(false) end
	f.MouseEnter:Connect(function() tw(f, {BackgroundColor3 = C.rowHover}) end)
	f.MouseLeave:Connect(function() tw(f, {BackgroundColor3 = C.row}) end)
	f.Activated:Connect(function()
		S[key] = not S[key]
		render(true)
		notify(name .. (S[key] and "  •  ON" or "  •  OFF"), S[key])
		if cb then cb(S[key]) end
	end)
end

local function slider(parent, name, key, min, max, step, suffix, cb)
	local page = curPage
	local f = row(parent, 54, nil, name)
	tl(f, {Text = name, Size = UDim2.new(1, -100, 0, 28), Position = UDim2.fromOffset(12, 0), TextColor3 = C.text, Font = Enum.Font.GothamMedium, TextSize = 12, TextXAlignment = Enum.TextXAlignment.Left, TextTruncate = Enum.TextTruncate.AtEnd})
	local val = new("TextBox", {
		Text = "", Size = UDim2.fromOffset(74, 20), AnchorPoint = Vector2.new(1, 0), Position = UDim2.new(1, -10, 0, 6),
		BackgroundColor3 = C.panel, TextColor3 = C.red, Font = Enum.Font.GothamBold, TextSize = 11, ClearTextOnFocus = true,
	}, f)
	corner(val, 6)
	local hit = new("TextButton", {Text = "", AutoButtonColor = false, Size = UDim2.new(1, -24, 0, 22), Position = UDim2.fromOffset(12, 28), BackgroundTransparency = 1}, f)
	local bar = new("Frame", {Size = UDim2.new(1, 0, 0, 6), AnchorPoint = Vector2.new(0, 0.5), Position = UDim2.new(0, 0, 0.5, 0), BackgroundColor3 = C.off, BorderSizePixel = 0}, hit)
	corner(bar, 3)
	local fill = new("Frame", {Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = C.red, BorderSizePixel = 0}, bar)
	corner(fill, 3)
	new("UIGradient", {Color = ColorSequence.new(C.redDark, RED)}, fill)
	local knob = new("Frame", {Size = UDim2.fromOffset(14, 14), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.new(0, 0, 0.5, 0), BackgroundColor3 = WHITE, BorderSizePixel = 0}, bar)
	corner(knob, 7)
	stroke(knob, C.red, 2)
	local dec = step >= 1 and 0 or (step >= 0.1 and 1 or 2)
	local function render()
		local rel = math.clamp((S[key] - min) / (max - min), 0, 1)
		fill.Size = UDim2.new(rel, 0, 1, 0)
		knob.Position = UDim2.new(rel, 0, 0.5, 0)
		val.Text = string.format("%." .. dec .. "f", S[key]) .. (suffix or "")
	end
	render()
	refresh[key] = render
	local function setV(v)
		S[key] = math.clamp(math.floor(v / step + 0.5) * step, min, max)
		render()
		if cb then cb(S[key]) end
	end
	local function setX(x)
		local rel = math.clamp((x - hit.AbsolutePosition.X) / math.max(hit.AbsoluteSize.X, 1), 0, 1)
		setV(min + (max - min) * rel)
	end
	val.FocusLost:Connect(function()
		local n = tonumber(val.Text:match("-?%d+%.?%d*"))
		if n then setV(n) else render() end
	end)
	local dragging, dInput = false, nil
	local function isPress(i) return i.UserInputType == Enum.UserInputType.MouseButton1 or i.UserInputType == Enum.UserInputType.Touch end
	track(hit.InputBegan:Connect(function(i)
		if isPress(i) then dragging = true; dInput = i; page.ScrollingEnabled = false; setX(i.Position.X) end
	end))
	track(UIS.InputChanged:Connect(function(i)
		if dragging and (i.UserInputType == Enum.UserInputType.MouseMovement or (i.UserInputType == Enum.UserInputType.Touch and i == dInput)) then
			setX(i.Position.X)
		end
	end))
	track(UIS.InputEnded:Connect(function(i)
		if dragging and isPress(i) and (i.UserInputType == Enum.UserInputType.MouseButton1 or i == dInput) then
			dragging = false; page.ScrollingEnabled = true
		end
	end))
end

local function arrows(f)
	local box = new("Frame", {Size = UDim2.fromOffset(156, 24), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0), BackgroundTransparency = 1}, f)
	local function mk(t, x)
		local b = new("TextButton", {Text = t, Size = UDim2.fromOffset(24, 24), Position = UDim2.fromOffset(x, 0), BackgroundColor3 = C.panel, TextColor3 = C.red, Font = Enum.Font.GothamBlack, TextSize = 13, AutoButtonColor = false}, box)
		corner(b, 6)
		return b
	end
	local prev, nxt = mk("<", 0), mk(">", 132)
	local mid = new("TextButton", {Text = "", Size = UDim2.fromOffset(104, 24), Position = UDim2.fromOffset(26, 0), BackgroundColor3 = C.panel, TextColor3 = WHITE, Font = Enum.Font.GothamBold, TextSize = 11, AutoButtonColor = false, TextTruncate = Enum.TextTruncate.AtEnd}, box)
	corner(mid, 6)
	return prev, mid, nxt
end

local function cycle(parent, name, key, options, cb)
	local f = row(parent, 36, nil, name)
	label(f, name, -176)
	local prev, mid, nxt = arrows(f)
	mid.Text = options[S[key]]
	local function set(i)
		S[key] = ((i - 1) % #options) + 1
		mid.Text = options[S[key]]
		if cb then cb(S[key]) end
	end
	refresh[key] = function() mid.Text = options[S[key]] end
	prev.Activated:Connect(function() set(S[key] - 1) end)
	nxt.Activated:Connect(function() set(S[key] + 1) end)
	mid.Activated:Connect(function() set(S[key] + 1) end)
	return mid
end

local function picker(parent, name, key, getList, cb)
	local f = row(parent, 36, nil, name)
	label(f, name, -176)
	local prev, mid, nxt = arrows(f)
	local prevR = refresh[key]
	local function show() mid.Text = S[key] end
	refresh[key] = function() if prevR then prevR() end; show() end
	if S[key] == "—" then
		local l0 = getList()
		if #l0 > 0 then S[key] = l0[1] end
	end
	show()
	local function step(d)
		local list = getList()
		if #list == 0 then
			S[key] = "—"
		else
			local idx = table.find(list, S[key]) or (d > 0 and 0 or 1)
			S[key] = list[((idx - 1 + d) % #list) + 1]
		end
		refresh[key]()
		if cb then cb(S[key]) end
	end
	prev.Activated:Connect(function() step(-1) end)
	nxt.Activated:Connect(function() step(1) end)
	mid.Activated:Connect(function() step(1) end)
	return mid
end

local function colorPick(parent, name, key, cb)
	local f = row(parent, 40, nil, name)
	label(f, name, -170)
	local box = new("Frame", {Size = UDim2.fromOffset(#COLORS * 24, 24), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -10, 0.5, 0), BackgroundTransparency = 1}, f)
	local sws = {}
	local function render()
		for i, sw in ipairs(sws) do sw.st.Color = (i == S[key]) and WHITE or C.line; sw.st.Thickness = (i == S[key]) and 2 or 1 end
	end
	for i, c in ipairs(COLORS) do
		local b = new("TextButton", {Text = "", Size = UDim2.fromOffset(20, 20), Position = UDim2.fromOffset((i - 1) * 24, 2), BackgroundColor3 = c[2], AutoButtonColor = false}, box)
		corner(b, 10)
		sws[i] = {st = stroke(b, C.line, 1)}
		b.Activated:Connect(function() S[key] = i; render(); if cb then cb(i) end end)
	end
	render()
	refresh[key] = render
end

local function textInput(parent, name, placeholder, cb)
	local f = row(parent, 36, nil, name)
	label(f, name, -176)
	local box = new("TextBox", {
		Text = "", PlaceholderText = placeholder or "", PlaceholderColor3 = C.dim, Size = UDim2.fromOffset(156, 24),
		AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0), BackgroundColor3 = C.panel, TextColor3 = WHITE,
		Font = Enum.Font.GothamMedium, TextSize = 11, ClearTextOnFocus = false, TextTruncate = Enum.TextTruncate.AtEnd,
	}, f)
	corner(box, 6)
	box.FocusLost:Connect(function(enter) if cb then cb(box.Text, enter) end end)
	return box
end

local function bindRow(parent, name, key)
	local f = row(parent, 36, nil, name)
	label(f, name, -150)
	local b = new("TextButton", {
		Text = S[key], Size = UDim2.fromOffset(116, 24), AnchorPoint = Vector2.new(1, 0.5), Position = UDim2.new(1, -8, 0.5, 0),
		BackgroundColor3 = C.panel, TextColor3 = C.red, Font = Enum.Font.GothamBold, TextSize = 11, AutoButtonColor = false,
	}, f)
	corner(b, 6)
	refresh[key] = function() b.Text = S[key] end
	b.Activated:Connect(function()
		b.Text = "pressione uma tecla..."
		local c
		c = UIS.InputBegan:Connect(function(i)
			if i.UserInputType == Enum.UserInputType.Keyboard then
				S[key] = i.KeyCode.Name
				b.Text = S[key]
				c:Disconnect()
			end
		end)
		task.delay(6, function() if c.Connected then c:Disconnect(); b.Text = S[key] end end)
	end)
end

local function button(parent, name, cb, secondary)
	local b = new("TextButton", {
		Text = name, Size = UDim2.new(1, 0, 0, 36), BackgroundColor3 = secondary and C.row or C.red, TextColor3 = secondary and WHITE or BLACK,
		Font = Enum.Font.GothamBlack, TextSize = 12, AutoButtonColor = false, LayoutOrder = nextOrder(parent),
	}, parent)
	corner(b, 8)
	b:SetAttribute("sn", name:lower())
	if secondary then stroke(b, C.redDark, 1) else new("UIGradient", {Rotation = 90, Color = ColorSequence.new(RED, C.redDark)}, b) end
	b.Activated:Connect(cb)
	return b
end

local function status(parent, text, h)
	local r = row(parent, h or 36)
	return tl(r, {
		Text = text, Size = UDim2.new(1, -20, 1, 0), Position = UDim2.fromOffset(10, 0), TextColor3 = C.dim, TextSize = 11,
		TextWrapped = true, TextXAlignment = Enum.TextXAlignment.Left, TextYAlignment = Enum.TextYAlignment.Center,
	})
end

---------------------------------------------------------------- v6: SERVIÇOS E MÓDULOS
local Lighting, TeleportService, HttpService, Stats = svc("Lighting"), svc("TeleportService"), svc("HttpService"), svc("Stats")
local Teams, RS = svc("Teams"), svc("ReplicatedStorage")
local nc = newcclosure or function(f) return f end
local alive = true

local function myRoot()
	local ch = LP.Character
	return ch and ch:FindFirstChild("HumanoidRootPart"), ch and ch:FindFirstChildOfClass("Humanoid")
end

local function playerNames()
	local l = {}
	for _, p in ipairs(plist) do l[#l + 1] = p.Name end
	table.sort(l)
	return l
end

---------------------------------------------------------------- DANO POR HIT (hook só sob demanda)
do
	local armUntil = 0
	local function dmgMult() return math.max(1, math.ceil(S.dmgWant / math.max(S.dmgBase, 1))) end

	local function touchHit(tool)
		local h = tool:FindFirstChild("Handle")
		local root = myRoot()
		if not h or not root or not firetouchinterest then return end
		local best, bd = nil, S.dmgReach
		for _, p in ipairs(plist) do
			local i = live(p)
			if i and isEnemy(p, S.dmgTeam) then
				local d = (i.root.Position - root.Position).Magnitude
				if d <= bd then bd = d; best = i end
			end
		end
		if best then
			task.spawn(function()
				for _ = 1, dmgMult() do
					pcall(firetouchinterest, h, best.root, 0)
					pcall(firetouchinterest, h, best.root, 1)
					task.wait()
				end
			end)
		end
	end

	local oldNC, hooked = nil, false
	function M.dmgHook()
		if hooked or not hookmetamethod then return end
		hooked = true
		pcall(function()
			oldNC = hookmetamethod(game, "__namecall", nc(function(self, ...)
				if alive and S.dmgOn and S.dmgMode == 1 and os.clock() < armUntil and not checkcaller() then
					if getnamecallmethod() == "FireServer" and typeof(self) == "Instance" and self:IsA("RemoteEvent") then
						local args = table.pack(...)
						local extra = dmgMult() - 1
						if extra > 0 then
							task.spawn(function()
								for _ = 1, extra do pcall(self.FireServer, self, table.unpack(args, 1, args.n)) end
							end)
						end
					end
				end
				return oldNC(self, ...)
			end))
		end)
	end

	local watched = setmetatable({}, {__mode = "k"})
	local function watch(t)
		if not t:IsA("Tool") or watched[t] then return end
		watched[t] = true
		track(t.Activated:Connect(function()
			armUntil = os.clock() + 0.35
			if S.dmgOn and S.dmgMode == 1 then M.dmgHook() end
			if S.dmgOn and S.dmgMode == 2 then touchHit(t) end
		end))
	end
	local function watchAll(parent)
		for _, t in ipairs(parent:GetChildren()) do watch(t) end
		track(parent.ChildAdded:Connect(watch))
	end
	watchAll(LP:WaitForChild("Backpack"))
	if LP.Character then watchAll(LP.Character) end
	track(LP.CharacterAdded:Connect(function(ch) watchAll(ch); watchAll(LP:WaitForChild("Backpack")) end))
end

---------------------------------------------------------------- TELEPORTE E ESPECTAR
do
	function M.tpCF(cf)
		local root = myRoot()
		if not root then notify("Personagem não carregado", false) return false end
		task.spawn(function()
			for _ = 1, 8 do
				if not root.Parent then break end
				root.CFrame = cf
				root.AssemblyLinearVelocity = Vector3.zero
				root.AssemblyAngularVelocity = Vector3.zero
				task.wait()
			end
		end)
		return true
	end
	function M.tpPlayer(name)
		local p = Players:FindFirstChild(name or "")
		if not p or p == LP then notify("Selecione um jogador", false) return end
		local tr = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if not tr then notify(p.Name .. " está sem personagem", false) return end
		if M.tpCF(tr.CFrame * CFrame.new(0, 0, 3)) then notify("Teleportado até " .. p.Name) end
	end

	local rpTp = RaycastParams.new()
	rpTp.FilterType = Enum.RaycastFilterType.Exclude
	local function tpTo(x, y)
		local cam, root = getCam(), (myRoot())
		if not cam or not root then return end
		local ray = cam:ViewportPointToRay(x, y)
		rpTp.FilterDescendantsInstances = {LP.Character}
		local res = Workspace:Raycast(ray.Origin, ray.Direction * 2000, rpTp)
		if res then M.tpCF(CFrame.new(res.Position + Vector3.new(0, 3.5, 0))) end
	end
	function M.tpLook()
		local cam = getCam()
		if cam then tpTo(cam.ViewportSize.X / 2, cam.ViewportSize.Y / 2) end
	end
	track(UIS.InputBegan:Connect(function(i, gp)
		if gp or not S.clickTp then return end
		if i.UserInputType == Enum.UserInputType.MouseButton1 and UIS:IsKeyDown(Enum.KeyCode.LeftControl) then
			local m = UIS:GetMouseLocation()
			tpTo(m.X, m.Y)
		end
	end))

	-- espectar: a câmera fica presa no alvo mesmo quando ele morre e renasce
	local spec = {name = nil}
	local function camSelf()
		local cam = getCam()
		local root, hum = myRoot()
		if cam then cam.CameraSubject = hum or cam.CameraSubject end
	end
	function M.spectate(on)
		if on then
			local p = Players:FindFirstChild(S.plPick or "")
			if not p or p == LP then notify("Selecione um jogador", false) return end
			spec.name = p.Name
			TR.specOn = true
			notify("Espectando " .. p.Name)
		else
			spec.name = nil
			TR.specOn = false
			camSelf()
		end
	end
	function M.specStep()
		if not TR.specOn then return end
		local p = Players:FindFirstChild(spec.name or "")
		if not p then M.spectate(false) return end
		local h = p.Character and p.Character:FindFirstChildOfClass("Humanoid")
		local cam = getCam()
		if h and cam and cam.CameraSubject ~= h then cam.CameraSubject = h end
	end
	onCleanup(function() M.spectate(false) end)

	function M.savePos()
		local root = myRoot()
		if root then TR.saved = root.CFrame end
	end
	function M.loadPos()
		if TR.saved then M.tpCF(TR.saved) end
	end
	function M.sit()
		local _, hum = myRoot()
		if hum then hum.Sit = true end
	end

	-- puxar jogador: tenta um puxão real (via remote do próprio jogo, visto por todo mundo)
	-- e cai pro visual (só na sua tela) quando o jogo não tem esse recurso
	local PULLKW = {"pull", "grab", "drag", "carry", "tow", "hook", "net", "lasso", "capture", "arrest", "cuff", "kidnap", "puxa", "prender", "agarr"}
	local function pullRemotes()
		local out = {}
		for _, r in ipairs({RS, Workspace}) do
			for _, v in ipairs(r:GetDescendants()) do
				if v:IsA("RemoteEvent") or v:IsA("RemoteFunction") then
					local n = v.Name:lower()
					for _, k in ipairs(PULLKW) do
						if n:find(k, 1, true) then out[#out + 1] = v; break end
					end
				end
			end
		end
		return out
	end
	function M.pullReal()
		local p = Players:FindFirstChild(S.tpName or "")
		if not p or p == LP then notify("Selecione um jogador", false) return end
		local rems = pullRemotes()
		if #rems == 0 then
			notify("Esse jogo não tem remote de puxar. Use o visual.", false)
			return
		end
		local hit = 0
		for _, r in ipairs(rems) do
			for _, arg in ipairs({p, p.Character, p.Name, p.UserId}) do
				local ok = pcall(function()
					if r:IsA("RemoteFunction") then r:InvokeServer(arg) else r:FireServer(arg) end
				end)
				if ok then hit = hit + 1 end
			end
		end
		notify(hit > 0 and ("Tentei " .. #rems .. " remote(s) de puxar") or "Nenhum remote aceitou", hit > 0)
	end
	function M.pullToggle(on)
		S.pullOn = on
		if on then
			local p = Players:FindFirstChild(S.tpName or "")
			if not p or p == LP then
				S.pullOn = false
				if refresh.pullOn then refresh.pullOn() end
				notify("Selecione um jogador pra puxar", false)
				return
			end
			notify("Puxando " .. p.Name .. " (visual)")
		end
	end
	function M.pullStep()
		if not S.pullOn then return end
		local me = myRoot()
		local p = Players:FindFirstChild(S.tpName or "")
		if not me or not p or p == LP then
			S.pullOn = false
			if refresh.pullOn then refresh.pullOn() end
			return
		end
		local tr = p.Character and p.Character:FindFirstChild("HumanoidRootPart")
		if not tr then return end
		local behind = me.CFrame.LookVector * -1
		local target = me.Position + behind * S.pullDist + Vector3.new(0, S.pullHeight - 2, 0)
		tr.CFrame = CFrame.new(target, target - behind)
		tr.AssemblyLinearVelocity = Vector3.zero
		tr.AssemblyAngularVelocity = Vector3.zero
	end
	track(RunService.Heartbeat:Connect(function()
		if S.pullOn then pcall(M.pullStep) end
	end))
	onCleanup(function() S.pullOn = false end)
end

---------------------------------------------------------------- ZOOM, FREECAM, WAYPOINTS
do
	local zoomOrig
	function M.zoom(on)
		pcall(function()
			if on then
				zoomOrig = zoomOrig or {LP.CameraMaxZoomDistance, LP.CameraMinZoomDistance, LP.CameraMode}
				LP.CameraMaxZoomDistance = 1e5
				LP.CameraMinZoomDistance = 0.5
				LP.CameraMode = Enum.CameraMode.Classic
			elseif zoomOrig then
				LP.CameraMaxZoomDistance = zoomOrig[1]
				LP.CameraMinZoomDistance = zoomOrig[2]
				LP.CameraMode = zoomOrig[3]
				zoomOrig = nil
			end
		end)
	end
	onCleanup(function() M.zoom(false) end)

	local fc = {on = false, cf = nil, yaw = 0, pitch = 0}
	function M.fcSet(on)
		local cam = getCam()
		if not cam then return end
		if on and not fc.on then
			fc.on = true
			fc.cf = cam.CFrame
			local rx, ry = cam.CFrame:ToOrientation()
			fc.pitch, fc.yaw = rx, ry
			cam.CameraType = Enum.CameraType.Scriptable
			local root = myRoot()
			if root then root.Anchored = true end
		elseif not on and fc.on then
			fc.on = false
			cam.CameraType = Enum.CameraType.Custom
			local root = myRoot()
			if root then root.Anchored = false end
		end
	end
	track(UIS.InputChanged:Connect(function(i, gp)
		if not fc.on then return end
		local mouse = i.UserInputType == Enum.UserInputType.MouseMovement and UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
		local touch = i.UserInputType == Enum.UserInputType.Touch and not gp
		if mouse or touch then
			fc.yaw = fc.yaw - i.Delta.X * 0.004
			fc.pitch = math.clamp(fc.pitch - i.Delta.Y * 0.004, -1.5, 1.5)
		end
	end))
	function M.fcStep(cam, dt)
		if not fc.on then return end
		local root, hum = myRoot()
		if root and not root.Anchored then root.Anchored = true end
		local rot = CFrame.fromOrientation(fc.pitch, fc.yaw, 0)
		local md = hum and hum.MoveDirection or Vector3.zero
		local look, right = rot.LookVector, rot.RightVector
		local fl = Vector3.new(look.X, 0, look.Z)
		local fr = Vector3.new(right.X, 0, right.Z)
		fl = fl.Magnitude > 0 and fl.Unit or Vector3.zero
		fr = fr.Magnitude > 0 and fr.Unit or Vector3.zero
		local v = look * md:Dot(fl) + right * md:Dot(fr)
		local up = flyUp or UIS:IsKeyDown(Enum.KeyCode.E) or UIS:IsKeyDown(Enum.KeyCode.Space)
		local down = flyDown or UIS:IsKeyDown(Enum.KeyCode.Q) or UIS:IsKeyDown(Enum.KeyCode.LeftControl)
		v = v + Vector3.new(0, (up and 1 or 0) - (down and 1 or 0), 0)
		fc.cf = CFrame.new(fc.cf.Position + v * S.fcSpeed * dt) * rot
		cam.CFrame = fc.cf
	end
	onCleanup(function() M.fcSet(false) end)

	local wps, order = {}, {}
	function M.wpNames() return order end
	function M.wpSave()
		local root = myRoot()
		if not root then return end
		local n = #order + 1
		while wps["WP" .. n] do n = n + 1 end
		local name = "WP" .. n
		wps[name] = root.CFrame
		order[#order + 1] = name
		S.wpPick = name
		if refresh.wpPick then refresh.wpPick() end
		notify("Posição salva: " .. name)
	end
	function M.wpGo()
		local cf = wps[S.wpPick]
		if cf then M.tpCF(cf) end
	end
	function M.wpDel()
		local name = S.wpPick
		if wps[name] then
			wps[name] = nil
			table.remove(order, table.find(order, name))
			S.wpPick = order[#order] or "—"
			if refresh.wpPick then refresh.wpPick() end
		end
	end
end

---------------------------------------------------------------- EMOTES, POSES E INVISÍVEL (R6 + R15)
do
	-- invisível local: só você vê o personagem sumir
	local invSaved = setmetatable({}, {__mode = "k"})
	local active, origDisp = false, nil
	local function applyInvis(ch, alpha)
		for _, v in ipairs(ch:GetDescendants()) do
			if v:IsA("BasePart") or v:IsA("Decal") then
				if invSaved[v] == nil then invSaved[v] = v.Transparency end
				local target = math.max(invSaved[v], alpha)
				if v.Transparency ~= target then v.Transparency = target end
			end
		end
	end
	local function restoreInvis()
		for v, o in pairs(invSaved) do
			pcall(function() v.Transparency = o end)
			invSaved[v] = nil
		end
		local _, hum = myRoot()
		if hum and origDisp then pcall(function() hum.DisplayDistanceType = origDisp end) end
		origDisp = nil
	end
	task.spawn(function()
		while gui.Parent do
			local ch = LP.Character
			if S.invisOn and ch then
				active = true
				pcall(applyInvis, ch, S.invisAlpha)
				local hum = ch:FindFirstChildOfClass("Humanoid")
				if hum then
					if S.invisName then
						if hum.DisplayDistanceType ~= Enum.HumanoidDisplayDistanceType.None then
							origDisp = origDisp or hum.DisplayDistanceType
							hum.DisplayDistanceType = Enum.HumanoidDisplayDistanceType.None
						end
					elseif origDisp then
						hum.DisplayDistanceType = origDisp; origDisp = nil
					end
				end
			elseif active then
				active = false
				restoreInvis()
			end
			task.wait(0.25)
		end
	end)
	onCleanup(restoreInvis)

	-- emotes do Roblox (tenta o emote; se o jogo não tiver, manda /e no chat)
	function M.emote(name)
		local ok = false
		pcall(function()
			local _, hum = myRoot()
			if hum and hum.RigType == Enum.HumanoidRigType.R15 then ok = hum:PlayEmote(name) == true end
		end)
		if ok then return end
		pcall(function()
			local TCS = game:GetService("TextChatService")
			if TCS.ChatVersion == Enum.ChatVersion.TextChatService then
				local chs = TCS:FindFirstChild("TextChannels")
				local gen = chs and (chs:FindFirstChild("RBXGeneral") or chs:FindFirstChildOfClass("TextChannel"))
				if gen then gen:SendAsync("/e " .. name); ok = true end
			else
				local ev = RS:FindFirstChild("DefaultChatSystemChatEvents")
				local say = ev and ev:FindFirstChild("SayMessageRequest")
				if say then say:FireServer("/e " .. name, "All"); ok = true end
			end
		end)
		if not ok then notify("Esse jogo bloqueia emotes. Use as POSES.", false) end
	end

	-- poses feitas nas juntas dos braços (só R15, onde existem Shoulder/Elbow Motor6D)
	local pose = {name = nil, t0 = 0, arms = nil, orig = {}}
	local function V(x, y, z) return Vector3.new(x, y, z) end
	local function aimRot(d)
		d = d.Unit
		local from = V(0, -1, 0)
		local axis = from:Cross(d)
		if axis.Magnitude < 1e-4 then return from:Dot(d) > 0 and CFrame.new() or CFrame.Angles(math.pi, 0, 0) end
		return CFrame.fromAxisAngle(axis.Unit, math.acos(math.clamp(from:Dot(d), -1, 1)))
	end
	local POSES = {
		cruzado = function() return V(-0.35, -0.55, -0.75), V(-0.95, 0.08, -0.3), V(0.35, -0.55, -0.75), V(0.95, -0.02, -0.2) end,
		abertos = function() return V(1, 0, 0), V(1, 0, 0), V(-1, 0, 0), V(-1, 0, 0) end,
		apontar = function() return V(0.15, -0.05, -1), V(0.15, -0.02, -1), V(-0.1, -1, 0), V(-0.05, -1, -0.05) end,
		acenar = function(t) return V(0.75, 0.65, 0), V(0.35 + 0.55 * math.sin(t * 9), 0.95, 0), V(-0.1, -1, 0), V(0, -1, -0.05) end,
		comemorar = function(t)
			local s = math.sin(t * 12) * 0.25
			return V(0.45, 0.9, 0.1), V(0.2 + s, 1, 0), V(-0.45, 0.9, 0.1), V(-0.2 - s, 1, 0)
		end,
		dancar = function(t)
			local a, b = math.sin(t * 6), math.cos(t * 6)
			return V(0.8 * a + 0.3, 0.4 * b, -0.3), V(0.2, 0.9 * b, -0.4), V(0.8 * a - 0.3, -0.4 * b, -0.3), V(-0.2, -0.9 * b, -0.4)
		end,
	}
	local function grab(ch)
		local function m(part, motor)
			local p = ch:FindFirstChild(part)
			return p and p:FindFirstChild(motor)
		end
		local a = {rs = m("RightUpperArm", "RightShoulder"), re = m("RightLowerArm", "RightElbow"), ls = m("LeftUpperArm", "LeftShoulder"), le = m("LeftLowerArm", "LeftElbow"), ch = ch}
		if a.rs and a.re and a.ls and a.le then
			for _, k in ipairs({"rs", "re", "ls", "le"}) do pose.orig[a[k]] = a[k].C0 end
			return a
		end
	end
	local function restoreArms()
		for mo, c0 in pairs(pose.orig) do
			if mo.Parent then pcall(function() mo.C0 = c0 end) end
			pose.orig[mo] = nil
		end
	end
	function M.pose(name)
		restoreArms()
		pose.arms = nil
		pose.name = name
		pose.t0 = os.clock()
		if name then
			local _, hum = myRoot()
			if not hum then pose.name = nil return end
			if hum.RigType ~= Enum.HumanoidRigType.R15 then
				notify("Poses de braço só funcionam em R15", false)
				pose.name = nil
			end
		end
	end
	function M.poseActive() return pose.name ~= nil end
	local function setArm(sh, el, du, df)
		local rot = aimRot(du)
		sh.C0 = CFrame.new(pose.orig[sh].Position) * rot
		el.C0 = CFrame.new(pose.orig[el].Position) * aimRot(rot:VectorToObjectSpace(df))
		sh.Transform = CFrame.new()
		el.Transform = CFrame.new()
	end
	function M.poseStep()
		if not pose.name then return end
		local ch = LP.Character
		if not ch then return end
		if not pose.arms or pose.arms.ch ~= ch then
			restoreArms()
			pose.arms = grab(ch)
			if not pose.arms then return end
		end
		local hum = ch:FindFirstChildOfClass("Humanoid")
		local an = hum and hum:FindFirstChildOfClass("Animator")
		if an then
			for _, tr in ipairs(an:GetPlayingAnimationTracks()) do tr:Stop(0) end
		end
		local a = pose.arms
		local ru, rf, lu, lf = POSES[pose.name](os.clock() - pose.t0)
		setArm(a.rs, a.re, ru, rf)
		setArm(a.ls, a.le, lu, lf)
	end
	onCleanup(function() M.pose(nil) end)

	-- fantasma: o corpo vai pro fundo do mapa e só a raiz fica com você (R6 e R15)
	local G = {on = false}
	local function voidY()
		local h = Workspace.FallenPartsDestroyHeight
		if h < -5000 then h = -5000 end
		return h + 60
	end
	-- acha a junta que liga a raiz ao torso, seja ela "RootJoint" (R6) ou "Root" (R15),
	-- em qualquer um dos dois lados (Part0/Part1 varia de jogo pra jogo)
	local function findRootJoint(root, torso)
		for _, part in ipairs({root, torso}) do
			for _, j in ipairs(part:GetChildren()) do
				if j:IsA("Motor6D") and ((j.Part0 == root and j.Part1 == torso) or (j.Part0 == torso and j.Part1 == root)) then
					return j
				end
			end
		end
	end
	local function torsoOffset(rj, root, torso)
		-- devolve o deslocamento tal que torso.CFrame = root.CFrame * offset
		if rj.Part0 == root then return rj.C0 * rj.C1:Inverse() end
		return rj.C1 * rj.C0:Inverse()
	end
	local function ghostOff()
		local root, hum = myRoot()
		if G.torso and G.torso.Parent and root and G.off then
			G.torso.CFrame = root.CFrame * G.off
			G.torso.AssemblyLinearVelocity = Vector3.zero
		end
		if G.rj and G.rj.Parent then pcall(function() G.rj.Enabled = true end) end
		G.on, G.rj, G.torso, G.ch = false, nil, nil, nil
		local cam = getCam()
		if cam and hum and not TR.specOn then cam.CameraSubject = hum end
	end
	function M.ghostOn() return G.on end
	function M.ghostStep()
		if not S.invisGhost then
			if G.on then ghostOff() end
			return
		end
		local ch = LP.Character
		local root, hum = myRoot()
		if not ch or not root or not hum then return end
		if G.on and G.ch ~= ch then G.on, G.rj, G.torso, G.ch = false, nil, nil, nil end
		if not G.on then
			local torsoName = hum.RigType == Enum.HumanoidRigType.R6 and "Torso" or "LowerTorso"
			local torso = ch:FindFirstChild(torsoName)
			local rj = torso and findRootJoint(root, torso)
			if not rj or not torso then return end
			G.ch, G.torso, G.rj = ch, torso, rj
			G.off = torsoOffset(rj, root, torso)
			pcall(function() rj.Enabled = false end)
			G.on = true
			notify("Fantasma ativo (" .. (hum.RigType == Enum.HumanoidRigType.R6 and "R6" or "R15") .. ")")
		end
		if not G.torso.Parent then return end
		G.torso.CFrame = CFrame.new(root.Position.X, voidY(), root.Position.Z)
		G.torso.AssemblyLinearVelocity = Vector3.zero
		G.torso.AssemblyAngularVelocity = Vector3.zero
		local cam = getCam()
		if cam and not TR.specOn and not S.freecam and cam.CameraSubject ~= root then cam.CameraSubject = root end
	end
	track(RunService.Stepped:Connect(function()
		if pose.name then pcall(M.poseStep) end
		if S.invisGhost or G.on then pcall(M.ghostStep) end
	end))
	onCleanup(function() S.invisGhost = false; if G.on then ghostOff() end end)
end

---------------------------------------------------------------- GOD MODE
do
	local conn, curHum, ff
	local function detach()
		if conn then conn:Disconnect(); conn = nil end
		if ff then ff:Destroy(); ff = nil end
		if curHum then
			local h = curHum
			curHum = nil
			pcall(function() h:SetStateEnabled(Enum.HumanoidStateType.Dead, true) end)
		end
	end
	local function attach(hum, ch)
		detach()
		curHum = hum
		pcall(function() hum:SetStateEnabled(Enum.HumanoidStateType.Dead, false) end)
		conn = hum:GetPropertyChangedSignal("Health"):Connect(function()
			if S.godOn and hum.Health > 0 and hum.Health < hum.MaxHealth then hum.Health = hum.MaxHealth end
		end)
		ff = Instance.new("ForceField")
		ff.Visible = false
		ff.Parent = ch
	end
	function M.godStep()
		if not S.godOn then
			if curHum then detach() end
			return
		end
		local ch = LP.Character
		local hum = ch and ch:FindFirstChildOfClass("Humanoid")
		if not hum then return end
		if curHum ~= hum then attach(hum, ch) end
		if hum.Health > 0 and hum.Health < hum.MaxHealth then hum.Health = hum.MaxHealth end
		if ff and ff.Parent ~= ch then ff.Parent = ch end
	end
	onCleanup(detach)
end

---------------------------------------------------------------- TORCIDA / TIMES (usa o próprio sistema do jogo)
do
	local lastJoin = 0
	function M.teamNames()
		local l = {}
		for _, t in ipairs(Teams:GetTeams()) do l[#l + 1] = t.Name end
		return l
	end

	local function clickGui(b)
		local fired = false
		if getconnections then
			for _, sig in ipairs({b.MouseButton1Click, b.Activated, b.MouseButton1Down, b.MouseButton1Up}) do
				pcall(function()
					for _, c in ipairs(getconnections(sig)) do
						pcall(function() c:Fire() end)
						fired = true
					end
				end)
			end
		end
		if not fired and firesignal then
			pcall(firesignal, b.MouseButton1Click)
			pcall(firesignal, b.Activated)
			fired = true
		end
		return fired
	end

	function M.joinTeam(setStatus)
		if os.clock() - lastJoin < 3 then return end
		lastJoin = os.clock()
		local t = Teams:FindFirstChild(S.teamPick)
		if not t then setStatus("Escolha uma torcida primeiro") return end
		local name = t.Name:lower()
		local how
		local pg = LP:FindFirstChildOfClass("PlayerGui")
		if pg then
			for _, b in ipairs(pg:GetDescendants()) do
				if (b:IsA("TextButton") or b:IsA("ImageButton")) and not b:IsDescendantOf(gui) and b.AbsoluteSize.X > 0 then
					local tx = b:IsA("TextButton") and b.Text:lower() or ""
					if (tx ~= "" and tx:find(name, 1, true)) or b.Name:lower():find(name, 1, true) then
						if clickGui(b) then how = "botão do jogo" break end
					end
				end
			end
		end
		local root = myRoot()
		if not how and root and fireproximityprompt then
			for _, v in ipairs(Workspace:GetDescendants()) do
				if v:IsA("ProximityPrompt") then
					local par = v.Parent
					local pn = (v.Name .. " " .. (par and par.Name or "") .. " " .. v.ObjectText .. " " .. v.ActionText):lower()
					local pos = par and par:IsA("BasePart") and par.Position
					if pos and pn:find(name, 1, true) and (pos - root.Position).Magnitude <= v.MaxActivationDistance + 4 then
						pcall(fireproximityprompt, v)
						how = "prompt perto de você"
						break
					end
				end
			end
		end
		if S.teamLocal then
			pcall(function() LP.Team = t end)
			how = (how and (how .. " + ") or "") .. "visual local"
		end
		task.delay(0.8, function()
			local ok = LP.Team == t
			setStatus((how and ("Usei: " .. how) or "Nada do jogo achado (chegue perto do pad/prompt)") .. "  |  Time atual: " .. (LP.Team and LP.Team.Name or "nenhum") .. (ok and "  ✔" or ""))
		end)
	end

	function M.toSpawn()
		local t = Teams:FindFirstChild(S.teamPick)
		if not t then return end
		for _, v in ipairs(Workspace:GetDescendants()) do
			if v:IsA("SpawnLocation") and v.TeamColor == t.TeamColor then
				M.tpCF(v.CFrame * CFrame.new(0, 4, 0))
				return
			end
		end
	end
end

---------------------------------------------------------------- MUNDO (luz) E X-RAY
do
	local lightOrig
	local function lightRestore()
		if lightOrig then
			pcall(function()
				Lighting.Brightness = lightOrig.B; Lighting.GlobalShadows = lightOrig.G
				Lighting.Ambient = lightOrig.A; Lighting.FogEnd = lightOrig.F; Lighting.ClockTime = lightOrig.T
			end)
			lightOrig = nil
		end
	end
	task.spawn(function()
		while gui.Parent do
			if S.fullbright or S.noFog or S.clockOn then
				if not lightOrig then
					lightOrig = {B = Lighting.Brightness, G = Lighting.GlobalShadows, A = Lighting.Ambient, F = Lighting.FogEnd, T = Lighting.ClockTime}
				end
				if S.fullbright then
					Lighting.Brightness = S.brightness; Lighting.GlobalShadows = false; Lighting.Ambient = Color3.fromRGB(190, 190, 190)
				end
				if S.noFog then Lighting.FogEnd = 1e6 end
				if S.clockOn then Lighting.ClockTime = S.clockT end
			else
				lightRestore()
			end
			task.wait(0.5)
		end
	end)
	onCleanup(lightRestore)
end

---------------------------------------------------------------- OTIMIZAÇÃO
do
	local cats = {"part", "tex", "fx", "light", "snd", "acc", "post", "water", "grass", "xray"}
	local stores = {}
	for _, k in ipairs(cats) do stores[k] = setmetatable({}, {__mode = "k"}) end

	local function setp(cat, inst, prop, val)
		local st = stores[cat]
		local s = st[inst]
		if not s then s = {}; st[inst] = s end
		if s[prop] == nil then s[prop] = inst[prop] end
		if inst[prop] ~= val then inst[prop] = val end
	end
	local function restoreCat(cat)
		local st = stores[cat]
		for inst, props in pairs(st) do
			for k, v in pairs(props) do pcall(function() inst[k] = v end) end
			st[inst] = nil
		end
	end

	local function isCharPart(v)
		local m = v.Parent
		if m and m:FindFirstChildOfClass("Humanoid") then return true end
		m = m and m.Parent
		return m and m:FindFirstChildOfClass("Humanoid") and true or false
	end

	local function applyOne(v)
		if v:IsA("BasePart") then
			if S.opPlastic and not saved[v] and not (LP.Character and v:IsDescendantOf(LP.Character)) then
				setp("part", v, "Material", Enum.Material.SmoothPlastic)
				setp("part", v, "Reflectance", 0)
			end
			if S.xray and v.Transparency < S.xrayAlpha and not isCharPart(v) then
				setp("xray", v, "Transparency", S.xrayAlpha)
			end
		elseif v:IsA("Decal") or v:IsA("Texture") then
			if S.opNoTex then setp("tex", v, "Transparency", 1) end
		elseif v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") or v:IsA("Fire") or v:IsA("Smoke") or v:IsA("Sparkles") then
			if S.opNoPart then setp("fx", v, "Enabled", false) end
		elseif v:IsA("PointLight") or v:IsA("SpotLight") or v:IsA("SurfaceLight") then
			if S.opNoLight then setp("light", v, "Enabled", false) end
		elseif v:IsA("Sound") then
			if S.opNoSound then setp("snd", v, "Volume", 0) end
		end
	end

	local sweeping, again = false, false
	local function sweep()
		if sweeping then again = true return end
		sweeping = true
		task.spawn(function()
			repeat
				again = false
				local list = Workspace:GetDescendants()
				for i = 1, #list do
					local v = list[i]
					if v.Parent then pcall(applyOne, v) end
					if i % 250 == 0 then task.wait() end
				end
			until not again
			sweeping = false
		end)
	end
	M.resweep = function() sweep() end

	track(Workspace.DescendantAdded:Connect(function(v)
		if S.opPlastic or S.opNoTex or S.opNoPart or S.opNoLight or S.opNoSound or S.xray then
			task.defer(function() if v.Parent then pcall(applyOne, v) end end)
		end
	end))

	local function postOne(v)
		if v:IsA("PostEffect") then
			setp("post", v, "Enabled", false)
		elseif v:IsA("Atmosphere") then
			setp("post", v, "Density", 0); setp("post", v, "Haze", 0); setp("post", v, "Glare", 0)
		end
	end

	local applied = {}
	local catFlag = {part = "opPlastic", tex = "opNoTex", fx = "opNoPart", light = "opNoLight", snd = "opNoSound", xray = "xray"}
	local OL = {}
	local function qualityEnum(n)
		for _, e in ipairs(Enum.QualityLevel:GetEnumItems()) do
			if e.Value == n then return e end
		end
	end

	local function tick()
		local need = false
		for cat, key in pairs(catFlag) do
			local on = S[key] and true or false
			if on ~= (applied[cat] or false) then
				applied[cat] = on
				if on then need = true else restoreCat(cat) end
			end
		end
		if need then sweep() end

		if S.opNoShadow then
			if OL.shadows == nil then OL.shadows = Lighting.GlobalShadows end
			if Lighting.GlobalShadows then Lighting.GlobalShadows = false end
		elseif OL.shadows ~= nil then
			Lighting.GlobalShadows = OL.shadows; OL.shadows = nil
		end

		if S.opNoFx ~= (applied.post or false) then
			applied.post = S.opNoFx
			if not S.opNoFx then restoreCat("post") end
		end
		if S.opNoFx then
			for _, v in ipairs(Lighting:GetChildren()) do pcall(postOne, v) end
			local cam = getCam()
			if cam then for _, v in ipairs(cam:GetChildren()) do pcall(postOne, v) end end
		end

		local terr = Workspace.Terrain
		if S.opWater ~= (applied.water or false) then
			applied.water = S.opWater
			if S.opWater then
				pcall(function()
					setp("water", terr, "WaterWaveSize", 0); setp("water", terr, "WaterWaveSpeed", 0)
					setp("water", terr, "WaterReflectance", 0)
				end)
			else restoreCat("water") end
		end
		if S.opNoGrass ~= (applied.grass or false) then
			applied.grass = S.opNoGrass
			if S.opNoGrass then pcall(setp, "grass", terr, "Decoration", false) else restoreCat("grass") end
		end

		if S.opHideAcc ~= (applied.acc or false) then
			applied.acc = S.opHideAcc
			if not S.opHideAcc then restoreCat("acc") end
		end
		if S.opHideAcc then
			for _, p in ipairs(plist) do
				local c = p.Character
				if c then
					for _, a in ipairs(c:GetChildren()) do
						if a:IsA("Accessory") then
							local h = a:FindFirstChild("Handle")
							if h then pcall(setp, "acc", h, "Transparency", 1) end
						end
					end
				end
			end
		end

		if S.opLow then
			pcall(function()
				local r = settings().Rendering
				if OL.q == nil then OL.q = r.QualityLevel; OL.mesh = r.MeshPartDetailLevel end
				local e = qualityEnum(S.opQuality)
				if e and r.QualityLevel ~= e then r.QualityLevel = e end
				if r.MeshPartDetailLevel ~= Enum.MeshPartDetailLevel.Level04 then r.MeshPartDetailLevel = Enum.MeshPartDetailLevel.Level04 end
			end)
		elseif OL.q ~= nil then
			pcall(function()
				local r = settings().Rendering
				r.QualityLevel = OL.q
				if OL.mesh then r.MeshPartDetailLevel = OL.mesh end
			end)
			OL.q, OL.mesh = nil, nil
		end

		if setfpscap then
			if S.opFpsCap then
				if OL.cap == nil then OL.cap = (getfpscap and getfpscap()) or 60 end
				if OL.capSet ~= S.opCap then OL.capSet = S.opCap; pcall(setfpscap, S.opCap) end
			elseif OL.cap ~= nil then
				pcall(setfpscap, OL.cap); OL.cap, OL.capSet = nil, nil
			end
		end

		if S.opNo3D ~= (applied.r3d or false) then
			applied.r3d = S.opNo3D
			pcall(function() RunService:Set3dRenderingEnabled(not S.opNo3D) end)
		end
	end

	task.spawn(function()
		while gui.Parent do
			pcall(tick)
			task.wait(1)
		end
	end)

	local OPT_KEYS = {"opLow", "opNoShadow", "opNoFx", "opNoPart", "opNoLight", "opNoTex", "opPlastic", "opNoSound", "opWater", "opNoGrass", "opHideAcc"}
	function M.preset(name)
		for _, k in ipairs(OPT_KEYS) do S[k] = false end
		if name == "leve" then
			S.opLow = true; S.opQuality = 4
			S.opNoShadow = true; S.opNoFx = true; S.opNoPart = true; S.opWater = true; S.opNoGrass = true
		elseif name == "ultra" then
			S.opLow = true; S.opQuality = 1
			S.opNoShadow = true; S.opNoFx = true; S.opNoPart = true; S.opNoLight = true
			S.opNoTex = true; S.opPlastic = true; S.opWater = true; S.opNoGrass = true; S.opHideAcc = true
		end
		for _, fn in pairs(refresh) do pcall(fn) end
		notify(name == "off" and "Gráficos restaurados" or ("Perfil aplicado: " .. name))
	end

	function M.cleanMem()
		pcall(function() collectgarbage("collect") end)
		notify("Memória limpa")
	end

	function M.statsText(fps)
		local ping, mem = 0, 0
		pcall(function() ping = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue() + 0.5) end)
		pcall(function() mem = math.floor(Stats:GetTotalMemoryUsageMb() + 0.5) end)
		return string.format("FPS %d   |   Ping %d ms   |   Memória %d MB   |   Jogadores %d", fps, ping, mem, #Players:GetPlayers())
	end
	function M.liveStats()
		local ping = 0
		pcall(function() ping = math.floor(Stats.Network.ServerStatsItem["Data Ping"]:GetValue() + 0.5) end)
		return ping
	end

	onCleanup(function()
		for _, k in pairs(catFlag) do S[k] = false end
		S.opNoShadow, S.opNoFx, S.opWater, S.opNoGrass, S.opHideAcc, S.opLow, S.opFpsCap, S.opNo3D = false, false, false, false, false, false, false, false
		pcall(tick)
		for _, c in ipairs(cats) do restoreCat(c) end
	end)
end

---------------------------------------------------------------- MIRA CUSTOMIZADA (crosshair)
do
	local cf = new("Frame", {Name = "c", AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(2, 2), BackgroundTransparency = 1, Visible = false}, gui)
	local function bar() return new("Frame", {BorderSizePixel = 0, AnchorPoint = Vector2.new(0.5, 0.5)}, cf) end
	local up, dn, lf, rt, dot = bar(), bar(), bar(), bar(), bar()
	corner(dot, 4)
	task.spawn(function()
		while gui.Parent do
			if S.crossOn and not HIDE.on then
				P(cf, "Visible", true)
				P(cf, "Position", UDim2.new(0.5, S.crossX, 0.5, S.crossY))
				local s, g, t, c = S.crossSize, S.crossGap, S.crossThick, col(S.crossColor)
				local bars = S.crossStyle ~= 3
				P(up, "Visible", bars and S.crossStyle ~= 2); P(dn, "Visible", bars); P(lf, "Visible", bars); P(rt, "Visible", bars)
				P(up, "Size", UDim2.fromOffset(t, s)); P(dn, "Size", UDim2.fromOffset(t, s))
				P(lf, "Size", UDim2.fromOffset(s, t)); P(rt, "Size", UDim2.fromOffset(s, t))
				P(up, "Position", UDim2.fromOffset(0, -(g + s / 2))); P(dn, "Position", UDim2.fromOffset(0, g + s / 2))
				P(lf, "Position", UDim2.fromOffset(-(g + s / 2), 0)); P(rt, "Position", UDim2.fromOffset(g + s / 2, 0))
				P(dot, "Visible", S.crossDot or S.crossStyle == 3); P(dot, "Size", UDim2.fromOffset(t + 2, t + 2))
				for _, f in ipairs({up, dn, lf, rt, dot}) do P(f, "BackgroundColor3", c) end
			else
				P(cf, "Visible", false)
			end
			task.wait(0.2)
		end
	end)
end

---------------------------------------------------------------- RADAR
do
	local R = new("Frame", {Name = "r", Visible = false, BackgroundColor3 = C.bg, BackgroundTransparency = 0.35, BorderSizePixel = 0}, gui)
	corner(R, 999)
	stroke(R, C.red, 1.5)
	local me = new("Frame", {Size = UDim2.fromOffset(6, 6), AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), BackgroundColor3 = WHITE, BorderSizePixel = 0}, R)
	corner(me, 3)
	local dots = {}
	local function getDot(i)
		local d = dots[i]
		if not d then
			d = new("Frame", {Size = UDim2.fromOffset(6, 6), AnchorPoint = Vector2.new(0.5, 0.5), BorderSizePixel = 0}, R)
			corner(d, 3)
			dots[i] = d
		end
		return d
	end
	local corners = {{0, 0}, {1, 0}, {0, 1}, {1, 1}}
	task.spawn(function()
		while gui.Parent do
			if S.radarOn and not HIDE.on then
				local sz = S.radarSize
				local cn = corners[S.radarPos]
				P(R, "Visible", true); P(R, "Size", UDim2.fromOffset(sz, sz))
				P(R, "AnchorPoint", Vector2.new(cn[1], cn[2]))
				P(R, "Position", UDim2.new(cn[1], cn[1] == 0 and 12 or -12, cn[2], cn[2] == 0 and 78 or -12))
				local cam = getCam()
				if cam then
					local cp = cam.CFrame
					local look = cp.LookVector
					local flat = Vector3.new(look.X, 0, look.Z)
					local base = flat.Magnitude > 0.01 and CFrame.new(cp.Position, cp.Position + flat) or cp
					local half = sz / 2
					local range = S.radarRange
					local n = 0
					for _, p in ipairs(plist) do
						local i = live(p)
						if i and isEnemy(p, S.radarTeam) then
							local v = base:VectorToObjectSpace(i.root.Position - cp.Position)
							local x, y = v.X, v.Z
							local d = math.sqrt(x * x + y * y)
							local k = d > range and range / d or 1
							n = n + 1
							local dt = getDot(n)
							P(dt, "Visible", true)
							P(dt, "BackgroundColor3", col(S.espColor))
							dt.Position = UDim2.fromOffset(half + x * k / range * (half - 5), half + y * k / range * (half - 5))
						end
					end
					for j = n + 1, #dots do P(dots[j], "Visible", false) end
				end
			else
				P(R, "Visible", false)
			end
			task.wait(0.05)
		end
	end)
end

---------------------------------------------------------------- ESP DE ITENS NO CHÃO
do
	local items, objs, scanning, lastScan = {}, {}, false, 0
	local function scan()
		if scanning then return end
		scanning = true
		task.spawn(function()
			local list, n = {}, 0
			local d = Workspace:GetDescendants()
			for i = 1, #d do
				local v = d[i]
				if v:IsA("Tool") and v.Parent and not v.Parent:IsA("Backpack") and not Players:GetPlayerFromCharacter(v.Parent) then
					local h = v:FindFirstChild("Handle")
					if h and h:IsA("BasePart") then n = n + 1; list[n] = {tool = v, h = h} end
				end
				if i % 400 == 0 then task.wait() end
			end
			items = list
			scanning = false
		end)
	end
	task.spawn(function()
		while gui.Parent do
			if S.itemEsp and HAS_DRAW and not HIDE.on then
				if os.clock() - lastScan > 4 then lastScan = os.clock(); scan() end
				local cam = getCam()
				if cam then
					local cp = cam.CFrame.Position
					local n = 0
					for _, it in ipairs(items) do
						if it.h.Parent then
							local dist = (it.h.Position - cp).Magnitude
							if dist <= S.itemEspDist then
								local v, on = cam:WorldToViewportPoint(it.h.Position)
								if on then
									n = n + 1
									local t = objs[n]
									if not t then
										t = Drawing.new("Text"); t.Center = true; t.Outline = true; t.Font = 2; t.Size = 12
										objs[n] = t
									end
									P(t, "Text", it.tool.Name .. " [" .. math.floor(dist) .. "m]"); P(t, "Color", col(S.itemEspColor))
									P(t, "Position", Vector2.new(v.X, v.Y)); P(t, "Visible", true)
								end
							end
						end
					end
					for j = n + 1, #objs do P(objs[j], "Visible", false) end
				end
			else
				for _, t in ipairs(objs) do P(t, "Visible", false) end
			end
			task.wait(0.06)
		end
	end)
	onCleanup(function() for _, t in ipairs(objs) do pcall(function() t:Remove() end) end end)
end

---------------------------------------------------------------- ANTI-VOID
function M.voidStep(dt)
	if not S.antiVoid then return end
	TR.voidAcc = (TR.voidAcc or 0) + dt
	if TR.voidAcc < 0.25 then return end
	TR.voidAcc = 0
	local root, hum = myRoot()
	if not root then return end
	if hum and hum.FloorMaterial ~= Enum.Material.Air and root.Position.Y > S.voidY + 30 then TR.safeCF = root.CFrame end
	if root.Position.Y < S.voidY and TR.safeCF then
		root.AssemblyLinearVelocity = Vector3.zero
		root.CFrame = TR.safeCF + Vector3.new(0, 4, 0)
	end
end

---------------------------------------------------------------- JOGADORES: whitelist, info, copiar
function M.copy(txt)
	local ok = pcall(function() setclipboard(txt) end)
	notify(ok and "Copiado" or "Executor sem setclipboard", ok)
end
function M.wlToggle()
	local p = Players:FindFirstChild(S.plPick)
	if not p or p == LP then return end
	wl[p] = not wl[p] or nil
	notify(p.Name .. (wl[p] and " entrou na whitelist" or " saiu da whitelist"), wl[p] and true or false)
end
function M.wlList()
	local out = {}
	for p in pairs(wl) do out[#out + 1] = p.Name end
	table.sort(out)
	return #out > 0 and ("Whitelist: " .. table.concat(out, ", ")) or "Whitelist vazia"
end
function M.playerInfo()
	local p = Players:FindFirstChild(S.plPick)
	if not p then return "Nenhum jogador selecionado" end
	local i = live(p)
	local root = myRoot()
	local dist = (i and root) and math.floor((i.root.Position - root.Position).Magnitude) or nil
	local tool = i and i.c:FindFirstChildOfClass("Tool")
	return string.format("%s (@%s)\nID %d  |  Conta %d dias  |  Time: %s\nVida: %s  |  Dist: %s  |  Tool: %s%s",
		p.DisplayName, p.Name, p.UserId, p.AccountAge, p.Team and p.Team.Name or "—",
		i and tostring(math.floor(i.hum.Health)) or "—", dist and (dist .. "m") or "—", tool and tool.Name or "—",
		wl[p] and "  |  WHITELIST" or "")
end

---------------------------------------------------------------- SERVIDOR
function M.rejoin() pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, game.JobId, LP) end) end
function M.joinJob(id)
	if id and #id > 10 then pcall(function() TeleportService:TeleportToPlaceInstance(game.PlaceId, id, LP) end) end
end
function M.hop(order)
	task.spawn(function()
		local ok = pcall(function()
			local req = request or http_request or (syn and syn.request)
			if not req then error("sem request") end
			local res = req({Url = "https://games.roblox.com/v1/games/" .. game.PlaceId .. "/servers/Public?sortOrder=" .. order .. "&limit=100", Method = "GET"})
			local data = HttpService:JSONDecode(res.Body)
			for _, s in ipairs(data.data or {}) do
				if s.id ~= game.JobId and s.playing < s.maxPlayers then
					TeleportService:TeleportToPlaceInstance(game.PlaceId, s.id, LP)
					return
				end
			end
			error("nenhum")
		end)
		if not ok then notify("Nenhum servidor disponível", false) end
	end)
end
task.spawn(function()
	while gui.Parent do
		if S.autoRejoin then
			pcall(function()
				local g = CoreGui:FindFirstChild("RobloxPromptGui")
				local po = g and g:FindFirstChild("promptOverlay")
				if po and po:FindFirstChild("ErrorPrompt") then
					task.wait(2)
					TeleportService:Teleport(game.PlaceId, LP)
				end
			end)
		end
		task.wait(2)
	end
end)

---------------------------------------------------------------- ANTI-TELAGEM (pânico)
do
	local ACTIONS = {
		"aimOn", "hbOn", "hsOn", "espOn", "flyOn", "speedOn", "jumpOn", "infJump", "noclip", "spinOn", "gravOn", "fovOn", "dmgOn",
		"trigOn", "clickOn", "reachOn", "invisOn", "invisGhost", "nofall", "bhop", "zoomInf", "clickTp", "orbitOn", "followOn",
		"freecam", "godOn", "pullOn", "crossOn", "radarOn", "itemEsp", "fullbright", "noFog", "clockOn", "xray", "antiVoid",
		"opLow", "opNoShadow", "opNoFx", "opNoPart", "opNoLight", "opNoTex", "opPlastic", "opNoSound", "opWater", "opNoGrass",
		"opHideAcc", "opFpsCap", "opNo3D",
	}
	function M.hide(on)
		HIDE.on = on
		gui.Enabled = not on
	end
	function M.clean(on)
		if on then
			HIDE.snap = {}
			for _, k in ipairs(ACTIONS) do
				if S[k] then HIDE.snap[#HIDE.snap + 1] = k; S[k] = false end
			end
			M.fcSet(false); M.zoom(false); M.pose(nil); M.spectate(false)
			flyBtns.Visible = false
			HIDE.clean = true
		else
			for _, k in ipairs(HIDE.snap or {}) do S[k] = true end
			HIDE.snap, HIDE.clean = nil, false
			for _, fn in pairs(refresh) do pcall(fn) end
			flyBtns.Visible = S.flyOn or S.freecam
			if S.freecam then M.fcSet(true) end
			if S.zoomInf then M.zoom(true) end
		end
	end
	local ghostGui, ghostBtn
	local taps = {}
	function M.ghostUpdate()
		if not ghostGui then
			ghostGui = new("ScreenGui", {Name = rnd(10), ResetOnSpawn = false, IgnoreGuiInset = true, DisplayOrder = 1000})
			pcall(function() if syn and syn.protect_gui then syn.protect_gui(ghostGui) elseif protect_gui then protect_gui(ghostGui) end end)
			if not pcall(function() ghostGui.Parent = (gethui and gethui()) or CoreGui end) or not ghostGui.Parent then
				ghostGui.Parent = LP:WaitForChild("PlayerGui")
			end
			ghostBtn = new("TextButton", {Text = "", Size = UDim2.fromOffset(52, 52), BackgroundColor3 = WHITE, BackgroundTransparency = 0.96, AutoButtonColor = false}, ghostGui)
			corner(ghostBtn, 26)
			ghostBtn.Activated:Connect(function()
				local now = os.clock()
				taps[#taps + 1] = now
				while #taps > 0 and now - taps[1] > 1.5 do table.remove(taps, 1) end
				if #taps >= 3 then taps = {}; M.togglePanic() end
			end)
		end
		ghostGui.Enabled = S.ghostBtn
		local pos = ({{0.5, 0, 0, 4}, {0.5, 1, 0, -4}, {1, 0, -64, 4}, {0, 1, 6, -6}})[S.ghostCorner] or {0.5, 0, 0, 4}
		ghostBtn.AnchorPoint = Vector2.new(pos[1], pos[2])
		ghostBtn.Position = UDim2.new(pos[1], pos[3], pos[2], pos[4])
	end
	function M.togglePanic(forceOn, soft)
		local on = forceOn
		if on == nil then on = not HIDE.on end
		if on then
			if not UIS.KeyboardEnabled and not S.ghostBtn then S.ghostBtn = true; M.ghostUpdate() end
			if not soft and S.panicMode == 2 and not HIDE.clean then M.clean(true) end
			M.hide(true)
		else
			M.hide(false)
			if HIDE.clean then M.clean(false) end
		end
	end
	track(UIS.InputBegan:Connect(function(i, gp)
		if not gp and i.UserInputType == Enum.UserInputType.Keyboard and i.KeyCode.Name == S.panicKey then M.togglePanic() end
	end))
	track(UIS.WindowFocusReleased:Connect(function()
		if S.hideBlur and not HIDE.on then HIDE.auto = true; M.togglePanic(true, true) end
	end))
	track(UIS.WindowFocused:Connect(function()
		if HIDE.auto then HIDE.auto = false; M.togglePanic(false) end
	end))
	onCleanup(function()
		gui.Enabled = true
		HIDE.on = false
		if ghostGui then ghostGui:Destroy(); ghostGui = nil end
	end)
end

---------------------------------------------------------------- CONFIGS
do
	local ROOT, DIR = "XIT_TFJ", "XIT_TFJ/configs"
	local SKIP = {tpName = true, plPick = true, teamPick = true, wpPick = true, cfgPick = true, freecam = true, zoomInf = true, pullOn = true}
	local function ensure()
		pcall(function()
			if makefolder and isfolder then
				if not isfolder(ROOT) then makefolder(ROOT) end
				if not isfolder(DIR) then makefolder(DIR) end
			end
		end)
	end
	local function snapshot()
		local t = {}
		for k, v in pairs(S) do
			local ty = type(v)
			if not SKIP[k] and (ty == "boolean" or ty == "number" or ty == "string") then t[k] = v end
		end
		return t
	end
	local DEFAULTS = snapshot()
	local function applyTable(t)
		for k, v in pairs(t) do
			if S[k] ~= nil and not SKIP[k] and type(S[k]) == type(v) then S[k] = v end
		end
		for _, fn in pairs(refresh) do pcall(fn) end
		flyBtns.Visible = S.flyOn
		winScale.Scale = uiScale * S.uiScaleMul
		M.ghostUpdate()
	end
	function M.cfgNames()
		local out = {}
		pcall(function()
			if listfiles then
				for _, f in ipairs(listfiles(DIR)) do
					local n = tostring(f):match("([^/\\]+)%.json$")
					if n then out[#out + 1] = n end
				end
			end
		end)
		table.sort(out)
		return out
	end
	function M.cfgSave(name)
		name = (name or ""):gsub("[^%w_%-]", "")
		if name == "" then notify("Nome inválido", false) return end
		ensure()
		local ok = pcall(function() writefile(DIR .. "/" .. name .. ".json", HttpService:JSONEncode(snapshot())) end)
		notify(ok and ("Config salva: " .. name) or "Executor sem writefile", ok)
		if ok then S.cfgPick = name; if refresh.cfgPick then refresh.cfgPick() end end
	end
	function M.cfgLoad(name)
		local ok, data = pcall(function() return HttpService:JSONDecode(readfile(DIR .. "/" .. tostring(name) .. ".json")) end)
		if ok and type(data) == "table" then applyTable(data); notify("Config carregada: " .. name)
		else notify("Config não encontrada", false) end
	end
	function M.cfgDelete(name)
		pcall(function() delfile(DIR .. "/" .. tostring(name) .. ".json") end)
		notify("Config apagada", false)
	end
	function M.cfgExport() M.copy(HttpService:JSONEncode(snapshot())) end
	function M.cfgImport(txt)
		local ok, d = pcall(function() return HttpService:JSONDecode(txt) end)
		if ok and type(d) == "table" then applyTable(d); notify("Config importada") else notify("JSON inválido", false) end
	end
	function M.cfgReset() applyTable(DEFAULTS); notify("Padrões restaurados") end
	function M.autoloadSet(name)
		ensure()
		pcall(function()
			if name then writefile(ROOT .. "/autoload.txt", name)
			elseif isfile(ROOT .. "/autoload.txt") then delfile(ROOT .. "/autoload.txt") end
		end)
		notify(name and ("Autoload: " .. name) or "Autoload desligado", name ~= nil)
	end
	function M.autoloadRun()
		local ok, name = pcall(function() return isfile and isfile(ROOT .. "/autoload.txt") and readfile(ROOT .. "/autoload.txt") end)
		if ok and name and name ~= "" then M.cfgLoad(name) end
	end
end

---------------------------------------------------------------- ABAS (construídas só quando abertas)
local function buildCombate()
	local cA = card("AIMBOT")
	toggle(cA, "Aimbot", "aimOn")
	cycle(cA, "Ativação", "aimMode", {"Sempre", "Botão dir. (PC)", "Tool na mão"})
	cycle(cA, "Mirar em", "aimPart", {"Cabeça", "Peito", "Raiz"})
	cycle(cA, "Prioridade do alvo", "aimTarget", {"Perto da mira", "Perto de mim", "Menor vida"})
	slider(cA, "Suavidade (100 = travado)", "aimSmooth", 1, 100, 1)
	slider(cA, "Tamanho do FOV", "aimFov", 20, 600, 5, "px")
	toggle(cA, "Mostrar círculo FOV", "aimShowFov")
	colorPick(cA, "Cor do FOV e da linha", "aimFovColor")
	slider(cA, "Distância máxima", "aimDist", 50, 3000, 50, "m")
	toggle(cA, "Ignorar meu time", "aimTeam")
	toggle(cA, "Checar parede", "aimWall")

	local cV = card("AIM AVANÇADO")
	toggle(cV, "Travar no alvo (sticky)", "aimSticky")
	toggle(cV, "Linha até o alvo", "aimLine")
	slider(cV, "Ajuste vertical da mira", "aimYOff", -3, 3, 0.1, " st")
	toggle(cV, "Predição de movimento", "aimPredOn")
	slider(cV, "Força da predição", "aimPred", 0, 0.5, 0.01)
	toggle(cV, "Ignorar amigos (tudo)", "ignFriends")
	toggle(cV, "Mirar só no jogador selecionado", "aimOnlyTarget")

	local cT = card("TRIGGERBOT")
	toggle(cT, "Atirar ao mirar no inimigo", "trigOn")
	slider(cT, "Intervalo entre tiros", "trigDelay", 0.02, 0.6, 0.01, "s")

	local cK = card("AUTO CLIQUE")
	toggle(cK, "Clicar com a tool na mão", "clickOn")
	slider(cK, "Intervalo do clique", "clickRate", 0.03, 1, 0.01, "s")

	local cR = card("ALCANCE DA ARMA (REACH)")
	toggle(cR, "Aumentar alcance da tool", "reachOn")
	slider(cR, "Tamanho do alcance", "reachSize", 4, 40, 1, " st")

	local cB = card("HITBOX")
	toggle(cB, "Hitbox", "hbOn")
	cycle(cB, "Prioridade (quem recebe)", "hbPriority", PRIORITY_NAMES)
	cycle(cB, "Parte do corpo", "hbPart", {"Raiz", "Tronco"})
	slider(cB, "Largura", "hbW", 2, 40, 0.5)
	slider(cB, "Altura", "hbH", 2, 40, 0.5)
	slider(cB, "Transparência", "hbTrans", 0, 1, 0.05)
	colorPick(cB, "Cor da hitbox", "hbColor")
	toggle(cB, "Ignorar meu time", "hbTeam")
	status(cB, "A prioridade decide quem recebe a hitbox: todos os inimigos, só o mais próximo de você, ou só o jogador escolhido na aba Jogadores.", 48)

	local cH = card("HEAD SIZE (CABEÇA GRANDE)")
	toggle(cH, "Head Size", "hsOn")
	cycle(cH, "Prioridade (quem recebe)", "hsPriority", PRIORITY_NAMES)
	slider(cH, "Tamanho da cabeça", "hsSize", 2, 40, 0.5, " st")
	slider(cH, "Altura (multiplicador)", "hsHeight", 0.5, 2, 0.05, "x")
	cycle(cH, "Visual", "hsMode", {"Invisível", "Cabeça visível", "Esfera marcada"})
	slider(cH, "Transparência", "hsTrans", 0, 1, 0.05)
	toggle(cH, "Pintar a cabeça", "hsPaint")
	colorPick(cH, "Cor (pintura/esfera)", "hsColor")
	slider(cH, "Distância máxima", "hsDist", 50, 3000, 50, "m")
	toggle(cH, "Ignorar meu time", "hsTeam")
	status(cH, "Mesma prioridade da hitbox: todos, só o mais próximo, ou só o jogador selecionado.", 36)

	local d1 = card("DANO POR HIT")
	toggle(d1, "Dano turbinado", "dmgOn", function(v) if v and S.dmgMode == 1 then M.dmgHook() end end)
	cycle(d1, "Modo", "dmgMode", {"Remote (arriscado)", "Toque (tool)"})
	slider(d1, "Dano desejado por hit", "dmgWant", 10, 200, 5)
	slider(d1, "Dano base da arma", "dmgBase", 1, 100, 1)
	slider(d1, "Alcance (modo toque)", "dmgReach", 5, 60, 1, "m")
	toggle(d1, "Ignorar meu time", "dmgTeam")
	status(d1, "Toque é o padrão e não usa hook. O modo Remote instala hook e é o mais fácil de ser detectado.", 48)

	local cM = card("MIRA (CROSSHAIR)")
	toggle(cM, "Mira customizada", "crossOn")
	cycle(cM, "Estilo", "crossStyle", {"Cruz", "T", "Só ponto"})
	slider(cM, "Tamanho", "crossSize", 2, 40, 1, "px")
	slider(cM, "Espaço central", "crossGap", 0, 20, 1, "px")
	slider(cM, "Espessura", "crossThick", 1, 6, 1, "px")
	toggle(cM, "Ponto central", "crossDot")
	colorPick(cM, "Cor da mira", "crossColor")
	slider(cM, "Posição horizontal (esq. ← → dir.)", "crossX", -400, 400, 1, "px")
	slider(cM, "Posição vertical (cima ← → baixo)", "crossY", -300, 300, 1, "px")
	button(cM, "CENTRALIZAR MIRA", function()
		S.crossX, S.crossY = 0, 0
		if refresh.crossX then refresh.crossX() end
		if refresh.crossY then refresh.crossY() end
	end, true)
	toggle(cM, "Aimbot e FOV seguem a mira (celular)", "crossLink")
end

local function buildEsp()
	if not HAS_DRAW then
		local w = card("AVISO")
		status(w, "Sem Drawing neste executor: só chams, radar e mira funcionam.", 36)
	end
	local e1 = card("GERAL")
	toggle(e1, "ESP ligado", "espOn")
	slider(e1, "Taxa de atualização", "espFps", 15, 240, 5, " fps")
	slider(e1, "Distância máxima", "espMaxDist", 100, 5000, 100, "m")
	toggle(e1, "Só inimigos", "espTeam")
	toggle(e1, "Usar cor do time", "espTeamColor")
	colorPick(e1, "Cor do ESP", "espColor")

	local e2 = card("CAIXA")
	toggle(e2, "Caixa", "espBox")
	cycle(e2, "Estilo", "espBoxStyle", {"Completa", "Cantos"})
	toggle(e2, "Preenchimento", "espFill")
	slider(e2, "Opacidade do preench.", "espFillOp", 0.05, 0.8, 0.05)

	local e3 = card("INFORMAÇÕES")
	toggle(e3, "Nome", "espName")
	cycle(e3, "Tipo de nome", "espNameMode", {"Display", "Usuário", "Os dois"})
	toggle(e3, "Distância", "espDist")
	toggle(e3, "Barra de vida", "espHealth")
	toggle(e3, "Arma na mão", "espWeapon")
	slider(e3, "Tamanho do texto", "espTextSize", 10, 22, 1)

	local e4 = card("LINHAS")
	toggle(e4, "Tracer", "espTracer")
	cycle(e4, "Origem do tracer", "espTracerFrom", {"Embaixo", "Centro", "Em cima"})
	toggle(e4, "Esqueleto", "espSkeleton")
	toggle(e4, "Círculo na cabeça", "espHead")

	local e5 = card("EXTRAS")
	toggle(e5, "Chams (brilho)", "espChams")
	slider(e5, "Preench. do chams", "espChamsFill", 0, 1, 0.05)
	toggle(e5, "Setas fora da tela", "espArrow")
	slider(e5, "Raio das setas", "espArrowR", 80, 400, 10, "px")

	local e6 = card("RADAR")
	toggle(e6, "Radar 2D", "radarOn")
	slider(e6, "Tamanho", "radarSize", 90, 260, 5, "px")
	slider(e6, "Alcance", "radarRange", 50, 1000, 10, "m")
	cycle(e6, "Posição", "radarPos", {"Topo esq.", "Topo dir.", "Base esq.", "Base dir."})
	toggle(e6, "Só inimigos", "radarTeam")

	local e7 = card("ITENS NO CHÃO")
	toggle(e7, "ESP de tools soltas", "itemEsp")
	slider(e7, "Distância máxima", "itemEspDist", 50, 3000, 50, "m")
	colorPick(e7, "Cor dos itens", "itemEspColor")
end

local function buildMovimento()
	local t1 = card("VOAR")
	toggle(t1, "Voar", "flyOn", function(v) flyBtns.Visible = v or S.freecam end)
	slider(t1, "Velocidade do voo", "flySpeed", 10, 300, 5)

	local t2 = card("VELOCIDADE")
	toggle(t2, "Velocidade", "speedOn")
	cycle(t2, "Modo", "speedMode", {"Velocity", "CFrame", "WalkSpeed"})
	slider(t2, "Valor", "speed", 16, 300, 2)

	local t3 = card("PULO")
	toggle(t3, "Pulo alto", "jumpOn")
	slider(t3, "Força do pulo", "jump", 50, 300, 5)
	toggle(t3, "Pulo infinito", "infJump")
	toggle(t3, "Bhop (pular andando)", "bhop")

	local t4 = card("COLISÃO E QUEDA")
	toggle(t4, "Noclip", "noclip")
	toggle(t4, "Sem dano/ragdoll de queda", "nofall")
	toggle(t4, "Anti-void (voltar se cair)", "antiVoid")
	slider(t4, "Altura do void", "voidY", -500, 100, 10, " y")

	local t5 = card("GRAVIDADE")
	toggle(t5, "Gravidade custom", "gravOn")
	slider(t5, "Gravidade", "gravity", 0, 300, 5)

	local t6 = card("TELEPORTE")
	picker(t6, "Jogador alvo", "tpName", playerNames)
	button(t6, "TELEPORTAR ATÉ O JOGADOR", function() M.tpPlayer(S.tpName) end)
	button(t6, "TELEPORTAR PRA ONDE EU OLHO", function() M.tpLook() end, true)
	toggle(t6, "Ctrl + clique teleporta (PC)", "clickTp")

	local t9 = card("PUXAR JOGADOR")
	button(t9, "TENTAR PUXÃO REAL (TODO MUNDO VÊ)", function() M.pullReal() end)
	status(t9, "Procura um remote de puxar/arrastar/prender que o próprio jogo já tenha e usa ele. Só funciona se o jogo tiver esse recurso: mover o personagem de outro jogador sem passar pelo servidor dele não existe mais no Roblox atual (FilteringEnabled).", 64)
	toggle(t9, "Puxar visual (só na sua tela)", "pullOn", function(v) M.pullToggle(v) end)
	slider(t9, "Distância do puxão (atrás de você)", "pullDist", 1, 15, 0.5, " st")
	slider(t9, "Altura do puxão", "pullHeight", 0, 6, 0.5, " st")
	status(t9, "Esse aqui é só visual: o jogador parece preso perto de você na sua tela, mas continua normal pra ele e pros outros.", 36)

	local t7 = card("WAYPOINTS")
	picker(t7, "Posição salva", "wpPick", M.wpNames)
	button(t7, "SALVAR POSIÇÃO ATUAL", function() M.wpSave() end)
	button(t7, "IR PARA A POSIÇÃO", function() M.wpGo() end, true)
	button(t7, "APAGAR POSIÇÃO", function() M.wpDel() end, true)

	local tC = card("CÂMERA")
	toggle(tC, "FOV da câmera", "fovOn")
	slider(tC, "Valor do FOV", "camFov", 40, 120, 1)
	toggle(tC, "Freecam", "freecam", function(v) M.fcSet(v); flyBtns.Visible = v or S.flyOn end)
	slider(tC, "Velocidade da freecam", "fcSpeed", 10, 300, 5)
	toggle(tC, "Zoom sem limite", "zoomInf", function(v) M.zoom(v) end)
end

local function buildTroll()
	local tG = card("GOD MODE")
	toggle(tG, "God Mode (imortal)", "godOn")
	status(tG, "Mantém a vida cheia, bloqueia a morte e coloca um ForceField local. Só funciona onde o jogo deixa o cliente mexer na vida; dano feito direto pelo servidor pode passar.", 72)

	local tI = card("INVISÍVEL")
	toggle(tI, "Invisível (só você vê sumir)", "invisOn")
	slider(tI, "Nível de invisibilidade", "invisAlpha", 0.1, 1, 0.05)
	toggle(tI, "Esconder meu nome", "invisName")
	status(tI, "Efeito local: some o seu personagem só na sua tela.", 36)
	toggle(tI, "Invisível pros outros (fantasma)", "invisGhost")
	status(tI, "Funciona em R6 e R15. Manda o corpo pro fundo do mapa e deixa só a raiz com você. A câmera segue a raiz. Desligue pra o corpo voltar. Pode não funcionar em jogos com anticheat próprio.", 72)

	local t4 = card("GIRAR")
	toggle(t4, "Girar", "spinOn")
	slider(t4, "Velocidade do giro", "spinSpeed", 30, 3000, 30, "°/s")

	local t6 = card("SEGUIR JOGADOR ALVO")
	picker(t6, "Jogador alvo", "tpName", playerNames)
	toggle(t6, "Orbitar em volta", "orbitOn", function(v) if v then S.followOn = false; if refresh.followOn then refresh.followOn() end end end)
	slider(t6, "Velocidade da órbita", "orbitSpeed", 0.5, 12, 0.5)
	slider(t6, "Distância da órbita", "orbitDist", 3, 40, 1, " st")
	toggle(t6, "Grudar nas costas", "followOn", function(v) if v then S.orbitOn = false; if refresh.orbitOn then refresh.orbitOn() end end end)
	slider(t6, "Distância ao seguir", "followDist", 2, 30, 1, " st")

	local t7 = card("EMOTES DO ROBLOX")
	for _, e in ipairs({{"DANÇAR 1", "dance"}, {"DANÇAR 2", "dance2"}, {"DANÇAR 3", "dance3"}, {"RIR", "laugh"}, {"ACENAR", "wave"}, {"APONTAR", "point"}, {"COMEMORAR", "cheer"}}) do
		button(t7, e[1], function() M.emote(e[2]) end, true)
	end
	status(t7, "Usa o emote do próprio jogo. Se o jogo bloquear emotes, use as poses abaixo.", 36)

	local t8 = card("POSES (R15, OS OUTROS VEEM)")
	button(t8, "BRAÇOS CRUZADOS", function() M.pose("cruzado") end)
	button(t8, "BRAÇOS ABERTOS", function() M.pose("abertos") end, true)
	button(t8, "ACENAR", function() M.pose("acenar") end, true)
	button(t8, "COMEMORAR", function() M.pose("comemorar") end, true)
	button(t8, "APONTAR", function() M.pose("apontar") end, true)
	button(t8, "DANÇAR", function() M.pose("dancar") end, true)
	button(t8, "PARAR POSE", function() M.pose(nil) end)
	button(t8, "SENTAR", function() M.sit() end, true)
end

local infoLbl
local function buildJogadores()
	local j1 = card("ALVO")
	picker(j1, "Jogador", "plPick", playerNames, function() if infoLbl then infoLbl.Text = M.playerInfo() end end)
	button(j1, "TELEPORTAR ATÉ ELE", function() M.tpPlayer(S.plPick) end)
	button(j1, "ESPECTAR", function() M.spectate(true) end, true)
	button(j1, "PARAR DE ESPECTAR", function() M.spectate(false) end, true)
	status(j1, "Esse seletor também é usado como \"jogador selecionado\" na prioridade da hitbox, head size e aimbot.", 36)

	local j2 = card("INFORMAÇÕES")
	infoLbl = status(j2, M.playerInfo(), 72)
	button(j2, "ATUALIZAR INFO", function() infoLbl.Text = M.playerInfo() end, true)
	button(j2, "COPIAR NOME DE USUÁRIO", function() M.copy(S.plPick) end, true)
	button(j2, "COPIAR USER ID", function()
		local p = Players:FindFirstChild(S.plPick)
		if p then M.copy(tostring(p.UserId)) end
	end, true)

	local j3 = card("WHITELIST (NÃO MIRAR / NÃO EXPANDIR)")
	local wlLbl = status(j3, M.wlList(), 48)
	button(j3, "ADICIONAR / REMOVER SELECIONADO", function() M.wlToggle(); wlLbl.Text = M.wlList() end)
	status(j3, "Quem estiver na whitelist é ignorado por aimbot, hitbox, head size, ESP, radar e dano.", 48)
end

local function buildTorcida()
	local teamStatus
	local m1 = card("ENTRAR NUM TIME")
	picker(m1, "Torcida", "teamPick", M.teamNames)
	teamStatus = status(m1, "Time atual: " .. (LP.Team and LP.Team.Name or "nenhum"), 60)
	button(m1, "ENTRAR NO TIME", function() M.joinTeam(function(txtv) teamStatus.Text = txtv end) end)
	toggle(m1, "Forçar visual local (só pra mim)", "teamLocal")
	button(m1, "IR PRO SPAWN DO TIME", function() M.toSpawn() end, true)
	status(m1, "Usa o botão ou prompt que o próprio jogo oferece. Não dispara remotes por conta própria.", 48)

	local m2 = card("TORCIDAS NO SERVIDOR")
	local countLbl = status(m2, "Toque em atualizar", 72)
	button(m2, "ATUALIZAR CONTAGEM", function()
		local out = {}
		for _, t in ipairs(Teams:GetTeams()) do out[#out + 1] = t.Name .. ": " .. #t:GetPlayers() end
		countLbl.Text = #out > 0 and table.concat(out, "  |  ") or "Esse jogo não usa Teams"
	end, true)
end

local function buildMundo()
	local w1 = card("VISUAL")
	toggle(w1, "Fullbright", "fullbright")
	slider(w1, "Brilho do fullbright", "brightness", 0, 5, 0.1)
	toggle(w1, "Sem neblina", "noFog")
	toggle(w1, "Hora fixa", "clockOn")
	slider(w1, "Hora do dia", "clockT", 0, 24, 0.5, "h")

	local wX = card("X-RAY")
	toggle(wX, "Ver através das paredes", "xray")
	slider(wX, "Transparência do mapa", "xrayAlpha", 0.1, 0.95, 0.05, "", function() if S.xray then M.resweep() end end)
	status(wX, "Efeito local: deixa as partes do mapa semitransparentes só na sua tela.", 36)

	local w2 = card("SERVIDOR")
	button(w2, "REENTRAR NO SERVIDOR", function() M.rejoin() end)
	button(w2, "TROCAR PARA SERVIDOR VAZIO", function() M.hop("Asc") end, true)
	button(w2, "TROCAR PARA SERVIDOR CHEIO", function() M.hop("Desc") end, true)
	button(w2, "COPIAR JOB ID", function() M.copy(game.JobId) end, true)
	textInput(w2, "Entrar por Job ID", "cole o Job ID", function(txt, enter) if enter then M.joinJob(txt) end end)
	toggle(w2, "Reconectar se cair/kickar", "autoRejoin")
end

local optStats
local function buildOtim()
	local o0 = card("STATUS")
	optStats = status(o0, "carregando...", 48)

	local o1 = card("PERFIS RÁPIDOS")
	button(o1, "MODO LEVE", function() M.preset("leve") end)
	button(o1, "MODO ULTRA LEVE", function() M.preset("ultra") end)
	button(o1, "RESTAURAR TUDO", function() M.preset("off") end, true)
	button(o1, "LIMPAR MEMÓRIA", function() M.cleanMem() end, true)

	local o2 = card("GRÁFICOS")
	toggle(o2, "Qualidade gráfica baixa", "opLow")
	slider(o2, "Nível de qualidade (1 = pior)", "opQuality", 1, 10, 1)
	toggle(o2, "Limitar FPS", "opFpsCap")
	slider(o2, "Limite de FPS", "opCap", 15, 240, 5, " fps")
	toggle(o2, "Tela preta (economiza GPU/bateria)", "opNo3D")

	local o3 = card("MAPA")
	toggle(o3, "Sem sombras", "opNoShadow")
	toggle(o3, "Sem efeitos (bloom, blur, névoa)", "opNoFx")
	toggle(o3, "Sem partículas/fogo/trails", "opNoPart")
	toggle(o3, "Desligar luzes", "opNoLight")
	toggle(o3, "Sem texturas/decals", "opNoTex")
	toggle(o3, "Materiais lisos (plástico)", "opPlastic")
	toggle(o3, "Água simples", "opWater")
	toggle(o3, "Sem grama", "opNoGrass")

	local o4 = card("JOGADORES E SOM")
	toggle(o4, "Esconder acessórios dos outros", "opHideAcc")
	toggle(o4, "Mutar sons do mapa", "opNoSound")
end

local function buildSeguranca()
	local s1 = card("ANTI-TELAGEM")
	status(s1, "Esconde o painel e as marcações na hora. No modo limpo, também desliga todas as funções e devolve o jogo ao normal.", 60)
	button(s1, "ESCONDER AGORA (PÂNICO)", function() M.togglePanic(true) end)
	button(s1, "VOLTAR (REATIVAR)", function() M.togglePanic(false) end, true)
	bindRow(s1, "Tecla de pânico (PC)", "panicKey")
	cycle(s1, "Modo do pânico", "panicMode", {"Só esconder", "Modo limpo"})
	toggle(s1, "Esconder ao sair da janela", "hideBlur")

	local s2 = card("BOTÃO FANTASMA (CELULAR)")
	toggle(s2, "Ativar botão fantasma", "ghostBtn", function() M.ghostUpdate() end)
	cycle(s2, "Posição", "ghostCorner", {"Topo centro", "Base centro", "Topo direita", "Base esquerda"}, function() M.ghostUpdate() end)
	status(s2, "Toque 3 vezes rápido no ponto invisível para esconder ou voltar. No celular, ele liga sozinho quando você aperta pânico.", 60)

	local s3 = card("PROTEÇÃO")
	status(s3, "A interface usa nome aleatório e fica no container protegido do executor, quando ele oferece isso.", 48)
	toggle(s3, "Anti-AFK", "afk")
	toggle(s3, "Notificações no painel", "notif")
end

local function buildConfig()
	local nameBox
	local c1 = card("CONFIGURAÇÕES SALVAS")
	nameBox = textInput(c1, "Nome da config", "ex: rank")
	picker(c1, "Config", "cfgPick", M.cfgNames)
	button(c1, "SALVAR CONFIG", function()
		M.cfgSave(nameBox.Text ~= "" and nameBox.Text or (S.cfgPick ~= "—" and S.cfgPick or "padrao"))
	end)
	button(c1, "CARREGAR CONFIG", function() M.cfgLoad(S.cfgPick) end, true)
	button(c1, "APAGAR CONFIG", function() M.cfgDelete(S.cfgPick) end, true)
	button(c1, "DEFINIR COMO AUTOLOAD", function() M.autoloadSet(S.cfgPick ~= "—" and S.cfgPick or nil) end, true)
	button(c1, "REMOVER AUTOLOAD", function() M.autoloadSet(nil) end, true)

	local c2 = card("COMPARTILHAR")
	button(c2, "COPIAR CONFIG ATUAL", function() M.cfgExport() end, true)
	textInput(c2, "Importar config", "cole o JSON", function(txt, enter) if enter and txt ~= "" then M.cfgImport(txt) end end)
	button(c2, "RESTAURAR PADRÕES", function() M.cfgReset() end, true)

	local c3 = card("PAINEL")
	toggle(c3, "Animações do painel", "uiAnim")
	toggle(c3, "Mostrar FPS no menu", "uiFps")
	slider(c3, "Tamanho do painel", "uiScaleMul", 0.6, 1.4, 0.05, "x", function(v) winScale.Scale = uiScale * v end)
	bindRow(c3, "Tecla do menu (PC)", "menuKey")

	local c4 = card("SCRIPT")
	button(c4, "DESCARREGAR SCRIPT", function() if env.XitCleanup then env.XitCleanup() end end)
end

makeTab("Combate", "⚔", "PRINCIPAL", buildCombate, "Combate", "Aimbot, hitbox, head size, dano e mira — com prioridade de alvo")
makeTab("ESP", "👁", "PRINCIPAL", buildEsp, "ESP", "Visão dos jogadores, radar e itens")
makeTab("Movimento", "🏃", "PRINCIPAL", buildMovimento, "Movimento", "Voo, velocidade, teleporte, puxar e câmera")
makeTab("Troll", "🎭", "PRINCIPAL", buildTroll, "Troll", "God mode, invisível, seguir, emotes e poses")
makeTab("Jogadores", "🎯", "SOCIAL", buildJogadores, "Jogadores", "Alvo, informações e whitelist")
makeTab("Torcida", "🚩", "SOCIAL", buildTorcida, "Torcida", "Entrar e acompanhar os times")
makeTab("Mundo", "🌍", "AMBIENTE", buildMundo, "Mundo", "Visual, x-ray e servidor")
makeTab("Otimização", "⚡", "AMBIENTE", buildOtim, "Otimização", "Mais FPS e menos consumo")
makeTab("Segurança", "🛡", "SISTEMA", buildSeguranca, "Segurança", "Anti-telagem e proteção")
makeTab("Config", "⚙", "SISTEMA", buildConfig, "Config", "Salvar, carregar e ajustar o painel")

panicBtn.Activated:Connect(function() M.togglePanic(true) end)

track({Disconnect = function()
	alive = false
	for _, f in ipairs(M.cleanups) do pcall(f) end
end})

selectTab("Combate")
if AUTO_LOGIN then notify("Acesso reconhecido") end
M.autoloadRun()

---------------------------------------------------------------- LOOPS
local hitAcc, fpsAcc, fpsFrames, lastFps, statAcc, stripAcc = 0, 0, 0, 60, 0, 0
track(RunService.Heartbeat:Connect(function(dt)
	hitAcc = hitAcc + dt
	if hitAcc >= 0.1 then
		hitAcc = 0
		pcall(reconcile)
		pcall(hitStep)
		if S.reachOn or reachH then pcall(reachStep) end
	end
	pcall(movStep, dt)
	if S.godOn then pcall(M.godStep) end
	if S.antiVoid then pcall(M.voidStep, dt) end
end))

RunService:BindToRenderStep("XitAim", Enum.RenderPriority.Camera.Value + 1, function(dt)
	local cam = getCam()
	if not cam then return end
	local now = os.clock()
	pcall(aimStep, cam, now)
	pcall(espStep, cam, now)
	if S.trigOn then pcall(trigStep, cam, now) end
	if S.clickOn then pcall(clickStep, now) end
	if S.freecam then pcall(M.fcStep, cam, dt) end
	if TR.specOn then pcall(M.specStep) end
	if M.poseActive() then pcall(M.poseStep) end
	if S.fovOn then
		P(cam, "FieldOfView", S.camFov); fovApplied = true
	elseif fovApplied then
		cam.FieldOfView = 70; fovApplied = false
		pcache[cam] = nil
	end
	if win.Visible and not HIDE.on then
		fpsAcc = fpsAcc + dt; fpsFrames = fpsFrames + 1
		if fpsAcc >= 0.5 then
			lastFps = math.floor(fpsFrames / fpsAcc + 0.5)
			fpsLbl.Text = "FPS " .. lastFps
			fpsAcc, fpsFrames = 0, 0
		end
		P(fpsLbl, "Visible", S.uiFps)
		stripAcc = stripAcc + dt
		if stripAcc >= 1 then
			stripAcc = 0
			fpsTop.Text = "FPS " .. lastFps
			fpsTop.TextColor3 = lastFps >= 45 and C.good or (lastFps >= 25 and C.warn or C.red)
			local ping = M.liveStats()
			pingTop.Text = "PING " .. ping .. "ms"
			plrTop.Text = "PLAYERS " .. #Players:GetPlayers()
		end
		if optStats and pages["Otimização"].Visible then
			statAcc = statAcc + dt
			if statAcc >= 1 then
				statAcc = 0
				optStats.Text = M.statsText(lastFps)
			end
		end
	end
end)

---------------------------------------------------------------- UNLOAD
local function unload()
	alive = false
	for _, c in ipairs(conns) do pcall(function() c:Disconnect() end) end
	pcall(function() RunService:UnbindFromRenderStep("XitAim") end)
	for part in pairs(saved) do restore(part) end
	for _, a in pairs(adorns) do pcall(function() a:Destroy() end) end
	for _, hl in pairs(highlights) do pcall(function() hl:Destroy() end) end
	for _, o in pairs(espObjs) do
		for _, d in ipairs(o.list) do pcall(function() d:Remove() end) end
	end
	if aimLineD then pcall(function() aimLineD:Remove() end) end
	flyClean()
	pcall(function()
		local h = LP.Character and LP.Character:FindFirstChildOfClass("Humanoid")
		if h then
			if wsApplied then h.WalkSpeed = origWS or 16 end
			if jpApplied then h.JumpPower = origJP or 50 end
			if TR.nfApplied then
				h:SetStateEnabled(Enum.HumanoidStateType.FallingDown, true)
				h:SetStateEnabled(Enum.HumanoidStateType.Ragdoll, true)
			end
		end
		Workspace.Gravity = origGrav
		if fovApplied then getCam().FieldOfView = 70 end
	end)
	pcall(function() holder:Destroy() end)
	pcall(function() gui:Destroy() end)
	env.XitCleanup = nil
end
env.XitCleanup = unload
closeBtn.Activated:Connect(unload)

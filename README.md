-- XIT DA FACÇÃO v5.3 | delta | vermelho & preto | TFJ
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

local S = {
	aimOn = false, aimMode = 1, aimPart = 1, aimSmooth = 40, aimFov = 150, aimShowFov = true, aimFovColor = 1,
	aimDist = 1000, aimTeam = true, aimWall = true, aimPredOn = false, aimPred = 0.12,
	hbOn = false, hbW = 8, hbH = 8, hbTrans = 0.7, hbColor = 1, hbTeam = true,
	hsOn = false, hsSize = 6, hsHeight = 1, hsMode = 1, hsTrans = 0.5, hsColor = 1, hsPaint = false, hsTeam = true, hsDist = 500,
	espOn = false, espFps = 90, espMaxDist = 2000, espTeam = true, espTeamColor = false, espColor = 1,
	espBox = true, espBoxStyle = 1, espFill = false, espFillOp = 0.15,
	espName = true, espDist = true, espHealth = true, espWeapon = false, espTextSize = 13,
	espTracer = false, espTracerFrom = 1, espSkeleton = false, espHead = false,
	espChams = false, espChamsFill = 0.5, espArrow = false, espArrowR = 160,
	flyOn = false, flySpeed = 60, speedOn = false, speedMode = 1, speed = 40,
	jumpOn = false, jump = 90, infJump = false, noclip = false,
	spinOn = false, spinSpeed = 720, gravOn = false, gravity = 100,
	fovOn = false, camFov = 90, afk = true, tpName = "—",
	dmgOn = false, dmgMode = 2, dmgWant = 40, dmgBase = 10, dmgReach = 15, dmgTeam = true,
	teamPick = "—", teamLocal = false, plPick = "—",
	fullbright = false, noFog = false, clockOn = false, clockT = 14,
	-- combate v4
	aimTarget = 1, aimSticky = false, aimYOff = 0, aimLine = false, ignFriends = false,
	trigOn = false, trigDelay = 0.12, clickOn = false, clickRate = 0.1, reachOn = false, reachSize = 12,
	-- troll v4
	invisOn = false, invisAlpha = 1, invisName = true, nofall = false, bhop = false, zoomInf = false,
	clickTp = false, orbitOn = false, orbitSpeed = 2, orbitDist = 8, followOn = false, followDist = 5,
	freecam = false, fcSpeed = 60, thirdP = false, godOn = false, invisGhost = false,
	-- otimizacao
	opLow = false, opQuality = 1, opNoShadow = false, opNoFx = false, opNoPart = false, opNoLight = false,
	opNoTex = false, opPlastic = false, opNoSound = false, opWater = false, opNoGrass = false,
	opHideAcc = false, opFpsCap = false, opCap = 60, opNo3D = false,
	uiAnim = true, uiFps = true, uiScaleMul = 1, notif = true,
	-- v5
	aimOnlyTarget = false, hbPart = 1, espNameMode = 1,
	crossOn = false, crossStyle = 1, crossSize = 10, crossGap = 4, crossThick = 2, crossColor = 1, crossDot = true, crossX = 0, crossY = 0, crossLink = false,
	radarOn = false, radarSize = 140, radarRange = 250, radarTeam = true, radarPos = 2,
	itemEsp = false, itemEspDist = 500, itemEspColor = 2,
	antiVoid = false, voidY = -300, xray = false, xrayAlpha = 0.6, brightness = 2, autoRejoin = false,
	hideBlur = false, ghostBtn = false, ghostCorner = 1, panicKey = "End", menuKey = "RightShift", panicMode = 2,
	wpPick = "—", cfgPick = "—",
}

local C = {
	bg = Color3.fromRGB(10, 10, 13), panel = Color3.fromRGB(15, 15, 19), card = Color3.fromRGB(21, 21, 27),
	row = Color3.fromRGB(29, 29, 37), rowHover = Color3.fromRGB(38, 38, 48), line = Color3.fromRGB(42, 42, 54),
	red = Color3.fromRGB(235, 25, 45), redDark = Color3.fromRGB(110, 8, 18), redSoft = Color3.fromRGB(46, 15, 21),
	text = Color3.fromRGB(238, 238, 242), dim = Color3.fromRGB(128, 128, 142), off = Color3.fromRGB(54, 54, 66),
	good = Color3.fromRGB(60, 220, 120),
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
		local fname = "tfj_logo_v1.png"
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

---------------------------------------------------------------- SISTEMA DE KEY (v2)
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
	local ks = math.clamp(math.min(vp.X / 420, vp.Y / 430), 0.6, 1.1)

	local dim = new("Frame", {Size = UDim2.fromScale(1, 1), BackgroundColor3 = BLACK, BackgroundTransparency = 0.4, BorderSizePixel = 0, Active = true}, gui)
	local kw = new("Frame", {
		AnchorPoint = Vector2.new(0.5, 0.5), Position = UDim2.fromScale(0.5, 0.5), Size = UDim2.fromOffset(380, 396),
		BackgroundColor3 = C.bg, BorderSizePixel = 0, Active = true,
	}, gui)
	corner(kw, 16)
	stroke(kw, C.line, 1)
	new("UIScale", {Scale = ks}, kw)
	local topbar = new("Frame", {Size = UDim2.new(1, -32, 0, 3), Position = UDim2.fromOffset(16, 0), BackgroundColor3 = C.red, BorderSizePixel = 0}, kw)
	corner(topbar, 2)
	new("UIGradient", {Color = ColorSequence.new({
		ColorSequenceKeypoint.new(0, C.redDark), ColorSequenceKeypoint.new(0.5, RED), ColorSequenceKeypoint.new(1, C.redDark),
	})}, topbar)

	local lg = logoImage("ImageLabel", {Size = UDim2.fromOffset(92, 92), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 24)}, kw)
	if not lg then
		lg = tl(kw, {
			Text = "TFJ", Size = UDim2.fromOffset(84, 84), AnchorPoint = Vector2.new(0.5, 0), Position = UDim2.new(0.5, 0, 0, 28),
			BackgroundTransparency = 0, BackgroundColor3 = C.red, TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 26,
		})
		corner(lg, 42)
	end
	tl(kw, {Text = "XIT DA FACÇÃO", Size = UDim2.new(1, 0, 0, 24), Position = UDim2.fromOffset(0, 124), TextColor3 = WHITE, Font = Enum.Font.GothamBlack, TextSize = 21})
	tl(kw, {Text = "TORCIDA FACÇÃO JOVEM  •  ACESSO PREMIUM", Size = UDim2.new(1, 0, 0, 14), Position = UDim2.fromOffset(0, 150), TextColor3 = C.red, Font = Enum.Font.GothamBold, TextSize = 10})
	new("Frame", {Size = UDim2.new(1, -48, 0, 1), Position = UDim2.fromOffset(24, 180), BackgroundColor3 = C.line, BorderSizePixel = 0}, kw)
	tl(kw, {Text = "LICENÇA DE ACESSO", Size = UDim2.new(1, -48, 0, 14), Position = UDim2.fromOffset(24, 188), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 10, TextXAlignment = Enum.TextXAlignment.Left})

	local inp = new("Frame", {Size = UDim2.new(1, -48, 0, 44), Position = UDim2.fromOffset(24, 208), BackgroundColor3 = C.row, BorderSizePixel = 0}, kw)
	corner(inp, 10)
	local inpStroke = stroke(inp, C.line, 1)
	local pill = tl(inp, {Text = "KEY", Size = UDim2.fromOffset(48, 44), BackgroundTransparency = 0, BackgroundColor3 = C.red, TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 12})
	corner(pill, 10)
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(RED, C.redDark)}, pill)
	local box = new("TextBox", {
		Text = "", PlaceholderText = "TFJ-XXXX-XXX", PlaceholderColor3 = C.dim, ClearTextOnFocus = false,
		Size = UDim2.new(1, -64, 1, 0), Position = UDim2.fromOffset(58, 0), BackgroundTransparency = 1,
		TextColor3 = WHITE, Font = Enum.Font.GothamMedium, TextSize = 14, TextXAlignment = Enum.TextXAlignment.Left,
	}, inp)
	box.Focused:Connect(function() inpStroke.Color = C.red end)
	box.FocusLost:Connect(function() inpStroke.Color = C.line end)

	local msg = tl(kw, {Text = "", Size = UDim2.new(1, -48, 0, 16), Position = UDim2.fromOffset(24, 258), TextColor3 = C.dim, Font = Enum.Font.GothamBold, TextSize = 11})

	local remember = true
	local chk = new("TextButton", {Text = "", Size = UDim2.fromOffset(18, 18), Position = UDim2.fromOffset(24, 282), BackgroundColor3 = C.row, AutoButtonColor = false}, kw)
	corner(chk, 5)
	stroke(chk, C.line, 1)
	local chkFill = new("Frame", {Size = UDim2.fromOffset(10, 10), Position = UDim2.fromOffset(4, 4), BackgroundColor3 = C.red, BorderSizePixel = 0}, chk)
	corner(chkFill, 3)
	chk.Activated:Connect(function() remember = not remember; chkFill.Visible = remember end)
	tl(kw, {Text = "Lembrar meu acesso neste dispositivo", Size = UDim2.new(1, -60, 0, 18), Position = UDim2.fromOffset(50, 282), TextColor3 = C.dim, TextSize = 11, TextXAlignment = Enum.TextXAlignment.Left})

	local btn = new("TextButton", {
		Text = "VALIDAR ACESSO", Size = UDim2.new(1, -48, 0, 46), Position = UDim2.fromOffset(24, 314), BackgroundColor3 = C.red,
		TextColor3 = BLACK, Font = Enum.Font.GothamBlack, TextSize = 14, AutoButtonColor = false,
	}, kw)
	corner(btn, 10)
	new("UIGradient", {Rotation = 90, Color = ColorSequence.new(RED, C.redDark)}, btn)

	local prog = new("Frame", {Size = UDim2.new(1, -48, 0, 46), Position = UDim2.fromOffset(24, 314), BackgroundTransparency = 1, Visible = false}, kw)
	local progLbl = tl(prog, {Text = "", Size = UDim2.new(1, 0, 0, 20), TextColor3 = C.text, Font = Enum.Font.GothamMedium, TextSize = 12})
	local track0 = new("Frame", {Size = UDim2.new(1, 0, 0, 6), Position = UDim2.fromOffset(0, 28), BackgroundColor3 = C.row, BorderSizePixel = 0}, prog)
	corner(track0, 3)
	local fill = new("Frame", {Size = UDim2.new(0, 0, 1, 0), BackgroundColor3 = C.red, BorderSizePixel = 0}, track0)
	corner(fill, 3)

	tl(kw, {Text = "v5.3  •  bonde do bate e roda  •  acesso protegido", Size = UDim2.new(1, 0, 0, 14), Position = UDim2.new(0, 0, 1, -24), TextColor3 = C.dim, TextSize = 10})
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
			for _, st in ipairs({{"Validando licença...", 0.3}, {"Carregando módulos...", 0.7}, {"Iniciando interface...", 1}}) do
				progLbl.Text = st[1]
				tw(fill, {Size = UDim2.new(st[2], 0, 1, 0)}, 0.35)
				task.wait(0.4)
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
-- mantém o cache sempre alinhado com o personagem atual (respawn, troca de cabeça, carregamento lento)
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

---------------------------------------------------------------- HITBOX / HITHEAD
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
	local cam = getCam()
	local cpos = cam and cam.CFrame.Position
	if not anyOn and not dirty then return end
	dirty = anyOn
	for _, p in ipairs(plist) do
		local i = info[p]
		if i then
			local alive = i.c.Parent and i.hum.Health > 0
			local hbOn = S.hbOn and alive and isEnemy(p, S.hbTeam)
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
				if S.hsOn and alive and inRange and isEnemy(p, S.hsTeam) then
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

---------------------------------------------------------------- TROLL
local TR = {orbit = 0, nfHum = nil, nfApplied = false, saved = nil}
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
		local down = flyDown o... (97 KB restante(s))

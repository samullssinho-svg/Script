--// TP MENU COMPLETO EM 1 SCRIPT (arrastável + minimizável)

local player = game.Players.LocalPlayer
local gui = Instance.new("ScreenGui", player:WaitForChild("PlayerGui"))
gui.ResetOnSpawn = false

-- posições salvas
local pos1 = nil
local pos2 = nil

-- auto tp
local autoTP = false
local autoIndex = 1

-- janela
local frame = Instance.new("Frame", gui)
frame.Size = UDim2.new(0, 230, 0, 200)
frame.Position = UDim2.new(0.05, 0, 0.1, 0)
frame.BackgroundColor3 = Color3.fromRGB(30, 30, 30)
frame.Active = true
frame.Draggable = true

local UICorner = Instance.new("UICorner", frame)
UICorner.CornerRadius = UDim.new(0, 10)

-- botão minimizar
local minBtn = Instance.new("TextButton", frame)
minBtn.Size = UDim2.new(0, 30, 0, 30)
minBtn.Position = UDim2.new(1, -35, 0, 5)
minBtn.BackgroundColor3 = Color3.fromRGB(50, 50, 50)
minBtn.Text = "-"
Instance.new("UICorner", minBtn)

-- corpo
local body = Instance.new("Frame", frame)
body.Size = UDim2.new(1, 0, 1, -40)
body.Position = UDim2.new(0, 0, 0, 40)
body.BackgroundTransparency = 1

local function CreateBtn(txt, y)
	local b = Instance.new("TextButton", body)
	b.Size = UDim2.new(1, -20, 0, 30)
	b.Position = UDim2.new(0, 10, 0, y)
	b.BackgroundColor3 = Color3.fromRGB(60, 60, 60)
	b.Text = txt
	Instance.new("UICorner", b)
	return b
end

local bSave1 = CreateBtn("Salvar Posição 1", 0)
local bSave2 = CreateBtn("Salvar Posição 2", 40)
local bTp1   = CreateBtn("Teleport Posição 1", 80)
local bTp2   = CreateBtn("Teleport Posição 2", 120)
local bAuto  = CreateBtn("AutoTP OFF", 160)

-- minimizar lógica
local minimized = false
minBtn.MouseButton1Click:Connect(function()
	minimized = not minimized
	body.Visible = not minimized
	frame.Size = minimized and UDim2.new(0, 230, 0, 40) or UDim2.new(0, 230, 0, 200)
end)

-- salvar posições
bSave1.MouseButton1Click:Connect(function()
	local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if hrp then pos1 = hrp.Position end
end)

bSave2.MouseButton1Click:Connect(function()
	local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if hrp then pos2 = hrp.Position end
end)

-- tp
local function TP(pos)
	local hrp = player.Character and player.Character:FindFirstChild("HumanoidRootPart")
	if hrp and pos then
		hrp.CFrame = CFrame.new(pos)
	end
end

bTp1.MouseButton1Click:Connect(function()
	TP(pos1)
end)

bTp2.MouseButton1Click:Connect(function()
	TP(pos2)
end)

-- auto tp
bAuto.MouseButton1Click:Connect(function()
	autoTP = not autoTP
	bAuto.Text = autoTP and "AutoTP ON" or "AutoTP OFF"
end)

-- loop auto tp
task.spawn(function()
	while true do
		if autoTP then
			if autoIndex == 1 then
				TP(pos1)
			else
				TP(pos2)
			end
		end
		task.wait(1)
	end
end)

-- StarterGui/ScreenGui/HitboxButton/LocalScript

local Players = game:GetService("Players")
local player = Players.LocalPlayer
local button = script.Parent

local hitboxDisabled = false

-- Função para ativar/desativar hitbox
local function setHitbox(char, enabled)
	if not char then return end
	for _, part in ipairs(char:GetDescendants()) do
		if part:IsA("BasePart") then
			part.CanCollide = enabled
			part.CanTouch = enabled
			part.CanQuery = enabled
		end
	end
	hitboxDisabled = not enabled
end

-- Detecta quando o personagem nasce
local function onCharacterAdded(char)
	setHitbox(char, true) -- começa com hitbox ligada
end

player.CharacterAdded:Connect(onCharacterAdded)
if player.Character then
	onCharacterAdded(player.Character)
end

-- Quando clicar no botão, alterna
button.MouseButton1Click:Connect(function()
	if player.Character then
		setHitbox(player.Character, hitboxDisabled)
		if hitboxDisabled then
			button.Text = "Ativar Hitbox"
		else
			button.Text = "Desativar Hitbox"
		end
	end
end)

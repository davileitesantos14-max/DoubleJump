local UserInputService = game:GetService("UserInputService")
local Workspace = game:GetService("Workspace")
local Players = game:GetService("Players")

local player = Players.LocalPlayer
local character = script.Parent
local humanoid = character:FindFirstChildOfClass("Humanoid")
if not humanoid then
	humanoid = character:WaitForChild("Humanoid")
end

local function getAttachment()
	local hrp = character:FindFirstChild("HumanoidRootPart")
	if not hrp then
		hrp = character:WaitForChild("HumanoidRootPart")
	end

	local attachment = hrp:FindFirstChild("Main")
	if not attachment then
		local attInScript = script:FindFirstChild("Main")
		if attInScript then
			attInScript.Parent = hrp
			attachment = attInScript
		end
	end
	return attachment
end

local function getParticleEmitters(attachment)
	local emitters = {}
	if attachment then
		for i, v in attachment:GetChildren() do
			if v:IsA("ParticleEmitter") then
				table.insert(emitters, v)
			end
		end
	end
	return emitters
end

local doubleJumpSound = Workspace:FindFirstChild("DoubleJump")

local jumpAnim = nil
local animator = humanoid:FindFirstChildOfClass("Animator")
if not animator then
	animator = humanoid:WaitForChild("Animator")
end

for i, track in humanoid:GetPlayingAnimationTracks() do
	if track.Name:lower():find("jump") then
		jumpAnim = track.Animation
		break
	end
end

if not jumpAnim and humanoid:FindFirstChild("Jump") then
	jumpAnim = humanoid.Jump
end

local canDoubleJump = false
local hasDoubleJumped = false
local jumpDebounce = false

local function disableParticles()
	local attachment = getAttachment()
	local particleEmitters = getParticleEmitters(attachment)
	for i, emitter in particleEmitters do
		emitter.Enabled = false
	end
end

local function onStateChanged(old, new)
	if new == Enum.HumanoidStateType.Landed or new == Enum.HumanoidStateType.Running or new == Enum.HumanoidStateType.Climbing then
		hasDoubleJumped = false
		canDoubleJump = false
		jumpDebounce = false
		disableParticles()
	elseif new == Enum.HumanoidStateType.Freefall then
		canDoubleJump = true
	end
end

humanoid.StateChanged:Connect(onStateChanged)

humanoid.Jumping:Connect(function(isActive)
	if isActive then
		canDoubleJump = true
		jumpDebounce = false
	end
end)

local function playParticles()
	local attachment = getAttachment()
	local particleEmitters = getParticleEmitters(attachment)
	for i, emitter in particleEmitters do
		emitter.Enabled = true
		emitter:Emit(10)
	end
	task.delay(0.2, function()
		for i, emitter in particleEmitters do
			emitter.Enabled = false
		end
	end)
end

local function playDoubleJumpSound()
	if doubleJumpSound then
		doubleJumpSound:Play()
	end
end

local function playJumpAnimation()
	if animator and jumpAnim then
		local track = animator:LoadAnimation(jumpAnim)
		track:Play()
	end
end

disableParticles()

UserInputService.InputBegan:Connect(function(input, gameProcessed)
	if gameProcessed then return end
	if input.KeyCode == Enum.KeyCode.Space then
		if canDoubleJump and not hasDoubleJumped and not jumpDebounce and humanoid:GetState() == Enum.HumanoidStateType.Freefall then
			hasDoubleJumped = true
			jumpDebounce = true

			humanoid:ChangeState(Enum.HumanoidStateType.Jumping)
			
			playParticles()
			playDoubleJumpSound()
			playJumpAnimation()
		end
	end
end)




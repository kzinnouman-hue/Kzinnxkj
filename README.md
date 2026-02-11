local bonde = script.Parent
local pathFolder = workspace:WaitForChild("Path")
local points = pathFolder:GetChildren()

table.sort(points, function(a, b)
	return a.Name < b.Name
end)

local speed = 20 -- velocidade

local function moveTo(point)
	local primary = bonde.PrimaryPart
	local distance = (primary.Position - point.Position).Magnitude
	local time = distance / speed

	local tweenService = game:GetService("TweenService")
	local tweenInfo = TweenInfo.new(time, Enum.EasingStyle.Linear)
	local goal = {CFrame = point.CFrame}

	local tween = tweenService:Create(primary, tweenInfo, goal)
	tween:Play()
	tween.Completed:Wait()
end

while true do
	for _, point in ipairs(points) do
		moveTo(point)
	end
end

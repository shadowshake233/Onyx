-- Combined Obsidian interface. Remote library API has not been live verified.
local Library = loadstring(game:HttpGet("https://raw.githubusercontent.com/deividcomsono/Obsidian/main/Library.lua"))()
local Window = Library:CreateWindow({Title = "Onyx", Footer = "Farm / Optimisations / Statistics / Webhook", AutoShow = true})
local alive = true
local enabled, egg, triple, noAnim = false, "Spikey Egg", false, true
local fpsCap, hideOthersPets, hideOthersChars, lowMaterials = 30, true, true, true
local notifyEnabled, url, allRar = false, "", false
local secretMentionId = ""
local function validDiscordId(value)
    local id = tostring(value or ""):match("^%s*(%d+)%s*$")
    if id and #id >= 17 and #id <= 20 then return id end
end
-- All Discord POSTs (including tests) share one rate-limit gate.
local discordBusy, nextDiscordPost = false, 0
local webhookGeneration = 0
local clearWebhookQueue
local function postDiscord(payload, stillValid)
    local endpoint = tostring(url or ""):match("^%s*(.-)%s*$")
    if endpoint == "" or endpoint == "YOUR_DISCORD_WEBHOOK_URL_HERE" then
        return false, "Set your webhook URL first."
    end
    local function active()
        return alive and url == endpoint and (not stillValid or stillValid())
    end
    while active() and discordBusy do task.wait(0.1) end
    if not active() then return false, "Cancelled." end
    discordBusy = true
    local ok, delivered, reason = pcall(function()
        local hs = game:GetService("HttpService")
        local body = hs:JSONEncode(payload)
        for attempt = 1, 4 do
            while active() and time() < nextDiscordPost do
                task.wait(math.min(0.25, nextDiscordPost - time()))
            end
            if not active() then return false, "Cancelled." end
            local requestOk, response = pcall(function()
                return request({Url=endpoint, Method="POST", Headers={["Content-Type"]="application/json"}, Body=body})
            end)
            nextDiscordPost = time() + 1.1
            if not requestOk then return false, "HTTP request failed." end
            local status = type(response) == "table" and tonumber(response.StatusCode or response.Status) or nil
            if status and status >= 200 and status < 300 then return true end
            if status ~= 429 then
                if status then return false, "Discord returned HTTP " .. tostring(status) end
                return false, "Request returned no HTTP status; check Discord."
            end
            local retryAfter = 0
            if type(response.Headers) == "table" then
                for key, value in pairs(response.Headers) do
                    if tostring(key):lower() == "retry-after" or tostring(key):lower() == "x-ratelimit-reset-after" then
                        retryAfter = math.max(retryAfter, tonumber(value) or 0)
                    end
                end
            end
            if type(response.Body) == "string" then
                local decoded, data = pcall(function() return hs:JSONDecode(response.Body) end)
                if decoded and type(data) == "table" then
                    retryAfter = math.max(retryAfter, tonumber(data.retry_after) or 0)
                end
            end
            if retryAfter <= 0 then retryAfter = 2 ^ attempt end
            nextDiscordPost = math.max(nextDiscordPost, time() + retryAfter + 0.15)
        end
        return false, "Discord rate limited the webhook after 4 attempts."
    end)
    discordBusy = false
    if not ok then return false, "Webhook processing failed." end
    return delivered, reason
end
local allowed = {Common=false, Unique=false, Rare=false, Epic=false, Legendary=true, Secret=true}
local connections = {}
local function track(c) table.insert(connections,c); return c end
local restoreHatch, notifierConnection
local optimized = false
local function startAuto()
local plrs = game:GetService("Players")
local rs = game:GetService("ReplicatedStorage")
local ws = game:GetService("Workspace")
local lp = plrs.LocalPlayer
local net = rs:WaitForChild("NetworkRemoteEvent")

local function run2(fn, ...)
	local old = getthreadidentity()
	setthreadidentity(2)
	local ok, res = pcall(fn, ...)
	setthreadidentity(old)
	return ok and res or nil
end

local eggSvc = run2(require, rs.Assets.Modules.EggService)

local oldSingle = eggSvc.HatchEgg
local oldMulti = eggSvc.MultiHatchEgg

eggSvc.HatchEgg = function(...)
	if noAnim then
		return
	end
	return oldSingle(...)
end

eggSvc.MultiHatchEgg = function(...)
	if noAnim then
		return
	end
	return oldMulti(...)
end

local function tpEgg(name)
	local char = lp.Character
	local hrp = char and char:FindFirstChild("HumanoidRootPart")
	local mdl = ws.Eggs:FindFirstChild(name)
	if not hrp or not mdl then
		return
	end

	local target = mdl.PrimaryPart or mdl:FindFirstChildWhichIsA("BasePart", true)
	if target and (hrp.Position - target.Position).Magnitude > 8 then
		hrp.CFrame = target.CFrame * CFrame.new(0, 3, 4)
		return true
	end
	return false
end

task.spawn(function()
	while alive and task.wait() do
		if alive and enabled then
			if tpEgg(egg) then
				task.wait(0.1)
			end

			if alive and enabled and triple then
				net:FireServer("PurchaseEgg", egg, true)
			elseif alive and enabled then
				net:FireServer("PurchaseEgg", egg)
			end

			local cd = 0
			task.wait(cd)
		end
	end
end)

return function() eggSvc.HatchEgg = oldSingle; eggSvc.MultiHatchEgg = oldMulti end

end
local function applyOptimisations()
local plrs = game:GetService("Players")
local ws = game:GetService("Workspace")
local lgt = game:GetService("Lighting")
local lp = plrs.LocalPlayer

if true then
	if setfpscap then
		setfpscap(fpsCap)
	end

	lgt.GlobalShadows = false
	lgt.FogEnd = 9e9
	lgt.Brightness = 1

	for _, v in ipairs(lgt:GetChildren()) do
		if v:IsA("PostEffect") or v:IsA("Atmosphere") or v:IsA("Sky") then
			if v:IsA("PostEffect") then
				v.Enabled = false
			else
				v:Destroy()
			end
		end
	end

	local function cleanObj(v)
		if v:IsA("ParticleEmitter") or v:IsA("Trail") or v:IsA("Beam") or v:IsA("Fire") or v:IsA("Smoke") or v:IsA("Sparkles") then
			v.Enabled = false
		elseif v:IsA("Explosion") then
			v.BlastPressure = 0
			v.BlastRadius = 0
		elseif lowMaterials then
			if v:IsA("BasePart") then
				v.Material = Enum.Material.SmoothPlastic
				v.CastShadow = false
				v.Reflectance = 0
                if v:IsA("MeshPart") then v.TextureID = "" end
			elseif v:IsA("Decal") or v:IsA("Texture") then
				v.Transparency = 1
			end
		end
	end

	for _, v in ipairs(ws:GetDescendants()) do
		cleanObj(v)
	end

	track(ws.DescendantAdded:Connect(cleanObj))

	local function hidePet(m)
		if not hideOthersPets then
			return
		end
		if not m.Name:find(lp.Name) then
			task.defer(function()
				m:Destroy()
			end)
		end
	end

	local petsFld = ws:FindFirstChild("Pets")
	if petsFld then
		for _, v in ipairs(petsFld:GetChildren()) do
			hidePet(v)
		end
		track(petsFld.ChildAdded:Connect(hidePet))
	end

	local function cleanChar(c)
		if not hideOthersChars or c == lp.Character then
			return
		end
		for _, v in ipairs(c:GetDescendants()) do
			if v:IsA("BasePart") or v:IsA("Decal") then
				v.Transparency = 1
			elseif v:IsA("Accessory") or v:IsA("Shirt") or v:IsA("Pants") or v:IsA("CharacterMesh") then
				v:Destroy()
			end
		end
	end

	for _, p in ipairs(plrs:GetPlayers()) do
		if p ~= lp and p.Character then
			cleanChar(p.Character)
		end
		track(p.CharacterAdded:Connect(cleanChar))
	end

	track(plrs.PlayerAdded:Connect(function(p)
		track(p.CharacterAdded:Connect(cleanChar))
	end))

	local ter = ws:FindFirstChildOfClass("Terrain")
	if ter then
		ter.WaterWaveSize = 0
		ter.WaterWaveSpeed = 0
		ter.WaterReflectance = 0
		ter.WaterTransparency = 0
	end

	settings().Rendering.QualityLevel = Enum.QualityLevel.Level01
end

end
local function startNotifier()
local plrs = game:GetService("Players")
local rs = game:GetService("ReplicatedStorage")
local hs = game:GetService("HttpService")

local lp = plrs.LocalPlayer
local net = rs:WaitForChild("NetworkRemoteEvent")

local function run2(fn, ...)
	local old = getthreadidentity()
	setthreadidentity(2)
	local ok, a, b, c = pcall(fn, ...)
	setthreadidentity(old)
	if ok then
		return a, b, c
	end
	return nil
end

local mods = rs.Assets.Modules
local eggSvc = run2(require, mods.EggService)
local itemSvc = run2(require, mods.ItemDataService)
local colSvc = run2(require, mods.RarityColorService)
local imgSvc = run2(require, mods.ImageService)

local pets = run2(itemSvc, "PetModule")
local hats = run2(itemSvc, "HatModule")
local eggs = run2(itemSvc, "EggModule")
local crates = run2(itemSvc, "CrateModule")



local function fmtNum(n)
	return tostring(math.floor(n + 0.5))
end

local function getOdds(egg, pet)
	local clean = pet:gsub("^Mythic ", "")
	local myth = pet:sub(1, 6) == "Mythic"
	local isCrate = typeof(egg) == "string" and egg:find("Crate") ~= nil
	local mod = isCrate and crates or eggs

	local data = mod[egg]
	if not data and mod.Products then
		for k, v in pairs(mod.Products) do
			if k ~= "Rarities" and v.Product == egg then
				data = mod[k]
				break
			end
		end
	end

	if data and data.Rarities then
		for _, v in ipairs(data.Rarities) do
			if v[1] == clean and type(v[2]) == "number" and v[2] > 0 then
				local oneIn = 100 / v[2]
				if myth then
					oneIn = oneIn * 200
				end
				return "1 in " .. fmtNum(oneIn)
			end
		end
	end

	return nil
end

local function toInt(c3)
	if typeof(c3) ~= "Color3" then
		return 8388736
	end
	local r = math.floor(c3.R * 255 + 0.5)
	local g = math.floor(c3.G * 255 + 0.5)
	local b = math.floor(c3.B * 255 + 0.5)
	return (r * 65536) + (g * 256) + b
end

local function fetchThumb(pet)
	local raw = run2(imgSvc, pet)

	if raw then
		local id = tostring(raw):match("%d+")
		if id then
			local res = request({
				Url = ("https://thumbnails.roblox.com/v1/assets?assetIds=%s&returnPolicy=PlaceHolder&size=420x420&format=Png&isCircular=false"):format(id);
				Method = "GET";
			})
			if res and res.StatusCode == 200 and res.Body then
				local dec = hs:JSONDecode(res.Body)
				if dec and dec.data and dec.data[1] and dec.data[1].imageUrl then
					return dec.data[1].imageUrl
				end
			end
		end
	end

	return nil
end

-- Bounded thumbnail URL cache; failed lookups are cached briefly too.
local thumbnailCache, thumbnailOrder = {}, {}
local function getThumb(pet)
    local now = time()
    local entry = thumbnailCache[pet]
    if entry and entry.expires > now then return entry.url end
    local ok, image = pcall(fetchThumb, pet)
    if not ok or type(image) ~= "string" then image = nil end
    if not entry then
        if #thumbnailOrder >= 500 then
            thumbnailCache[table.remove(thumbnailOrder, 1)] = nil
        end
        table.insert(thumbnailOrder, pet)
    end
    thumbnailCache[pet] = {url=image, expires=time() + (image and 1800 or 30)}
    return image
end

local normalQueue, secretQueue = {}, {}
local queueLimit, normalLimit, batchLimit = 500, 400, 5
local dropped, lastDropWarning = 0, -math.huge
local function noteDrop()
    dropped += 1
    if time() - lastDropWarning >= 10 then
        warn("[Onyx Webhook] Queue full; dropped " .. dropped .. " pending notification(s).")
        dropped, lastDropWarning = 0, time()
    end
end
clearWebhookQueue = function()
    webhookGeneration += 1
    table.clear(normalQueue)
    table.clear(secretQueue)
    dropped = 0
end

-- Classify/filter before queueing; never perform HTTP in the hatch event.
local function enqueue(egg, pet, shiny)
    if not alive or not notifyEnabled or url == "" or type(pet) ~= "string" then return end
    local generation = webhookGeneration
    local isCrate = typeof(egg) == "string" and egg:find("Crate") ~= nil
    local mod = isCrate and hats or pets
    local clean = pet:gsub("^Mythic ", "")
    local info = (mod and (mod[pet] or mod[clean])) or {}
    local baseRar = info.Rarity or "Unknown"
    local secret = baseRar == "Secret" or (eggSvc and (
        run2(eggSvc.IsSecretItem, eggSvc, pet) or run2(eggSvc.IsSecretItem, eggSvc, clean)))
    local rar = secret and "Secret" or baseRar
    local priority = secret and not isCrate
    if not allRar and not allowed[rar] and not (priority and validDiscordId(secretMentionId)) then return end
    if not alive or not notifyEnabled or generation ~= webhookGeneration then return end
    local job = {egg=egg, pet=pet, shiny=shiny, clean=clean, info=info, rar=rar,
        secret=secret, priority=priority, queuedAt=time()}
    if priority then
        if #normalQueue + #secretQueue >= queueLimit then
            if #normalQueue > 0 then table.remove(normalQueue, 1); noteDrop()
            else noteDrop(); return end
        end
        table.insert(secretQueue, job)
    else
        if #normalQueue >= normalLimit or #normalQueue + #secretQueue >= queueLimit then
            if #normalQueue > 0 then table.remove(normalQueue, 1); noteDrop()
            else noteDrop(); return end
        end
        table.insert(normalQueue, job)
    end
end

local function buildEmbed(job)
    local egg, pet, shiny, clean = job.egg, job.pet, job.shiny, job.clean
    local rar, secret = job.rar, job.secret
    local buffs = job.info.Buffs or {}
	local name = (shiny and "Shiny " or "") .. pet
	local odds = getOdds(egg, pet)
	local title = odds
		and string.format("🐶 %s %s Hatched!", name, odds)
		or string.format("🐶 %s Hatched!", name)

	local mult = shiny and 2 or 1
	local bub = (buffs.Bubbles or 0) * mult
	local gem = (buffs.Gems or 0) * mult
	local cnd = (buffs.Candy or 0) * mult
	local coin = (buffs.Coins or 0) * mult

	local lines = {
		string.format("👤 Username: **%s**", lp.Name);
		string.format("🥚 Rarity: **%s**", rar);
		string.format("🟣 Bubbles: **x%s**", tostring(bub));
		string.format("💎 Gems: **x%s**", tostring(gem));
		string.format("🍬 Candy: **x%s**", tostring(cnd));
		string.format("🪙 Coins: **x%s**", tostring(coin));
	}

	local rarCol = colSvc and colSvc.Colors and colSvc.Colors[rar]
	local col = secret and 9699539 or toInt(rarCol)
	local thumbOk, thumb = pcall(getThumb, clean)
    if not thumbOk then thumb = nil end

	local emb = {
		title = title;
		description = table.concat(lines, "\n");
		color = col;
	}

	if thumb then
		emb.thumbnail = { url = thumb }
	end

    return emb
end

-- One worker, rather than a spawned HTTP task for every hatch.
task.spawn(function()
    while alive do
        if not notifyEnabled or url == "" then
            if #normalQueue > 0 or #secretQueue > 0 then clearWebhookQueue() end
            task.wait(0.2)
        elseif #secretQueue == 0 and (#normalQueue == 0 or
            (#normalQueue < batchLimit and time() - normalQueue[1].queuedAt < 0.6)) then
            task.wait(0.1)
        else
            local generation = webhookGeneration
            local priority = #secretQueue > 0
            local jobs = {}
            if priority then
                jobs[1] = table.remove(secretQueue, 1)
            else
                for i = 1, math.min(batchLimit, #normalQueue) do
                    jobs[i] = table.remove(normalQueue, 1)
                end
            end
            local function current()
                return alive and notifyEnabled and generation == webhookGeneration
            end
            local payload = {embeds={}}
            for _, job in ipairs(jobs) do
                if not current() then break end
                local ok, embed = pcall(buildEmbed, job)
                if ok and embed then
                    table.insert(payload.embeds, embed)
                else
                    warn("[Onyx Webhook] Could not build a hatch notification.")
                end
            end
            if current() and #payload.embeds > 0 then
                local id = priority and validDiscordId(secretMentionId)
                if id then
                    payload.content = "<@" .. id .. ">"
                    payload.allowed_mentions = {users={id}}
                end
                local ok, reason = postDiscord(payload, current)
                if not ok and reason ~= "Cancelled." then warn("[Onyx Webhook] " .. reason) end
            end
        end
    end
    table.clear(normalQueue)
    table.clear(secretQueue)
    table.clear(thumbnailCache)
    table.clear(thumbnailOrder)
end)

return net.OnClientEvent:Connect(function(job, egg, res, _, shiny)
    if not alive or not notifyEnabled or job ~= "OpenEgg" then return end
    if typeof(res) == "string" then
        pcall(enqueue, egg, res, shiny == true)
    elseif typeof(res) == "table" then
        for _, v in ipairs(res) do
            if type(v) == "table" then pcall(enqueue, egg, v[1], v[3] == true) end
        end
    end
end)
end

local function safely(fn)
    local ok, result = pcall(fn)
    if not ok then Library:Notify(tostring(result), 5) end
    return ok, result
end
local Hatch = Window:AddTab("Farm", "egg"):AddLeftGroupbox("Egg hatching")
local PerfTab = Window:AddTab("Optimisations", "gauge")
local Perf = PerfTab:AddLeftGroupbox("Performance")
local StatsTab = Window:AddTab("Statistics", "chart-bar")
local Live = StatsTab:AddLeftGroupbox("Live statistics")
local RarityStats = StatsTab:AddRightGroupbox("Session hatch counters")
local Notify = Window:AddTab("Webhook", "bell"):AddLeftGroupbox("Discord notifications")
local function getEggNames()
    local names, seen = {}, {}
    local folder = game:GetService("Workspace"):FindFirstChild("Eggs")
    if folder then
        for _, model in ipairs(folder:GetChildren()) do
            if (model:IsA("Model") or model:IsA("BasePart")) and not seen[model.Name] then
                seen[model.Name] = true
                table.insert(names, model.Name)
            end
        end
    end
    table.sort(names)
    return names
end
local eggNames = getEggNames()
if not table.find(eggNames, egg) then egg = eggNames[1] or "" end
local EggDropdown = Hatch:AddDropdown("EggName", {
    Text = "Select egg", Values = eggNames, Default = table.find(eggNames, egg),
    Multi = false, AllowNull = true, Searchable = true,
    Callback = function(v) egg = v or "" end
})
Hatch:AddButton({Text = "Refresh eggs", Func = function()
    local names = getEggNames()
    local selected = table.find(names, egg) and egg or names[1]
    EggDropdown:SetValues(names)
    EggDropdown:SetValue(selected)
    egg = selected or ""
    Library:Notify("Found " .. #names .. " eggs", 3)
end})
Hatch:AddButton({Text = "Teleport to selected egg", Func = function()
    safely(function()
        local folder = game:GetService("Workspace"):FindFirstChild("Eggs")
        local selected = folder and folder:FindFirstChild(egg)
        if not selected then Library:Notify("Select an available egg first", 3); return end
        local char = game:GetService("Players").LocalPlayer.Character
        local root = char and char:FindFirstChild("HumanoidRootPart")
        local target = selected:IsA("BasePart") and selected or (selected:IsA("Model") and (selected.PrimaryPart or selected:FindFirstChildWhichIsA("BasePart", true)))
        if not root or not target then Library:Notify("Teleport unavailable", 3); return end
        root.CFrame = target.CFrame * CFrame.new(0, 3, 4)
        Library:Notify("Teleported to " .. egg, 3)
    end)
end})
Hatch:AddToggle("Triple", {Text="Triple hatch", Default=false, Callback=function(v) triple=v end})
Hatch:AddToggle("NoAnim", {Text="Skip hatch animations", Default=true, Callback=function(v) noAnim=v end})
Hatch:AddToggle("AutoOpen", {Text="Farm", Default=false, Callback=function(v)
    if v and not restoreHatch then
        local ok, result = safely(startAuto)
        if not ok then enabled=false; return end
        restoreHatch=result
    end
    enabled=v
end})
Perf:AddSlider("FPS", {Text="FPS cap", Default=30, Min=10, Max=120, Rounding=0, Callback=function(v)
    fpsCap=v
    if optimized and setfpscap then safely(function() setfpscap(v) end) end
end})
Perf:AddToggle("HidePets", {Text="Hide other pets", Default=true, Callback=function(v) hideOthersPets=v end})
Perf:AddToggle("HideChars", {Text="Hide other characters", Default=true, Callback=function(v) hideOthersChars=v end})
Perf:AddToggle("Materials", {Text="Low materials", Default=true, Callback=function(v) lowMaterials=v end})
-- Independent reversible rendering controls.
local RS = game:GetService("RunService")
local WS = game:GetService("Workspace")
local player = game:GetService("Players").LocalPlayer
local hideAllPets, hideMap, renderOff = false, false, false
local hidden = setmetatable({}, {__mode="k"})
local mapNames = {Map=true, Maps=true, World=true, Worlds=true, Islands=true, Geometry=true}
local function shouldHide(part)
    local root = part
    while root.Parent and root.Parent ~= WS do root = root.Parent end
    return root.Parent == WS and ((hideAllPets and root.Name == "Pets") or (hideMap and mapNames[root.Name] == true))
end
local function updatePart(part)
    if not part:IsA("BasePart") then return end
    if shouldHide(part) then
        if hidden[part] == nil then hidden[part] = part.LocalTransparencyModifier end
        part.LocalTransparencyModifier = 1
    elseif hidden[part] ~= nil then
        part.LocalTransparencyModifier = hidden[part]
        hidden[part] = nil
    end
end
local function refreshVisuals()
    for _, part in ipairs(WS:GetDescendants()) do updatePart(part) end
end
track(WS.DescendantAdded:Connect(updatePart))
Perf:AddToggle("Disable3D", {Text="Disable 3D rendering", Default=false, Callback=function(v)
    local ok = safely(function() RS:Set3dRenderingEnabled(not v) end)
    if ok then renderOff=v end
end})
Perf:AddToggle("HideAllPets", {Text="Disable all pet rendering", Default=false, Callback=function(v)
    hideAllPets=v; safely(refreshVisuals)
end})
Perf:AddToggle("HideMapGeometry", {Text="Hide map geometry", Default=false, Callback=function(v)
    hideMap=v; safely(refreshVisuals)
end})
Perf:AddLabel("Map hiding targets known top-level map folders only.", true)
local fpsLabel = Live:AddLabel("FPS: --")
local pingLabel = Live:AddLabel("Ping: --")
local memLabel = Live:AddLabel("Memory: --")
local eggLabel = Live:AddLabel("Total eggs: unavailable")
local bubbleLabel = Live:AddLabel("Total bubbles: unavailable")
local sessionLabel = Live:AddLabel("Session eggs: 0")
local rateLabel = Live:AddLabel("Eggs/min: 0")
local timeLabel = Live:AddLabel("Session: 00:00:00")
local renderLabel = Live:AddLabel("3D rendering: On")
local frames, sessionEggs = 0, 0
local started, lastSample = os.clock(), os.clock()
local rarityNames = {"Common", "Unique", "Rare", "Epic", "Legendary", "Secret", "Mythic", "Shiny", "Shiny Mythic"}
local counts, rarityLabels = {}, {}
for _, name in ipairs(rarityNames) do
    counts[name] = 0
    rarityLabels[name] = RarityStats:AddLabel(name .. ": 0")
end
RarityStats:AddLabel("Variant counters overlap with base rarities. Counts are session-only.", true)
local function resetStats()
    sessionEggs = 0
    started = os.clock()
    for _, name in ipairs(rarityNames) do
        counts[name] = 0
        rarityLabels[name]:SetText(name .. ": 0")
    end
end
RarityStats:AddButton({Text="Reset session statistics", Func=resetStats})
track(RS.RenderStepped:Connect(function() frames += 1 end))
local statRS = game:GetService("ReplicatedStorage")
local statNet = statRS:WaitForChild("NetworkRemoteEvent")
local statEggSvc, statPets
local function statCall(fn, ...)
    local old = getthreadidentity()
    setthreadidentity(2)
    local ok, value = pcall(fn, ...)
    setthreadidentity(old)
    if ok then return value end
end
local function loadStatMetadata()
    local mods = statRS:FindFirstChild("Assets")
    mods = mods and mods:FindFirstChild("Modules")
    if not mods then return end
    if not statEggSvc and mods:FindFirstChild("EggService") then
        statEggSvc = statCall(require, mods.EggService)
    end
    if not statPets and mods:FindFirstChild("ItemDataService") then
        local svc = statCall(require, mods.ItemDataService)
        if svc then statPets = statCall(svc, "PetModule") end
    end
end
local function recordHatch(pet, shiny)
    if type(pet) ~= "string" then return end
    local mythic = pet:sub(1,7) == "Mythic "
    local clean = pet:gsub("^Mythic ", "")
    sessionEggs += 1
    local rarity = nil
    local ok, result = pcall(function()
        if not statPets or not statEggSvc then loadStatMetadata() end
        local info = statPets and (statPets[pet] or statPets[clean])
        local secret = statEggSvc and statCall(statEggSvc.IsSecretItem, statEggSvc, pet)
        return secret and "Secret" or (info and info.Rarity) or "Unknown"
    end)
    if ok and counts[result] ~= nil and result ~= "Mythic" and result ~= "Shiny" and result ~= "Shiny Mythic" then rarity = result end
    if rarity then counts[rarity] += 1 end
    if mythic then counts.Mythic += 1 end
    if shiny then counts.Shiny += 1 end
    if mythic and shiny then counts["Shiny Mythic"] += 1 end
end
track(statNet.OnClientEvent:Connect(function(job, source, result, _, shiny)
    if job ~= "OpenEgg" or (type(source)=="string" and source:find("Crate")) then return end
    if type(result)=="string" then recordHatch(result, shiny == true)
    elseif type(result)=="table" then
        for _, entry in ipairs(result) do
            if type(entry)=="table" then recordHatch(entry[1], entry[3] == true) end
        end
    end
end))
local function readStat(names)
    local stats = player:FindFirstChild("leaderstats")
    for _, name in ipairs(names) do
        local obj = stats and stats:FindFirstChild(name)
        if obj and (obj:IsA("IntValue") or obj:IsA("NumberValue") or obj:IsA("StringValue")) then return tostring(obj.Value) end
        local value = player:GetAttribute(name)
        if type(value)=="number" or type(value)=="string" then return tostring(value) end
    end
    return "unavailable"
end
local statsService = game:GetService("Stats")
task.spawn(function()
    while alive do
        task.wait(1)
        if not alive then break end
        local now = os.clock()
        local elapsed = math.max(1, now-started)
        local fps = frames / math.max(0.001, now-lastSample)
        frames=0; lastSample=now
        fpsLabel:SetText(renderOff and "FPS: rendering off" or string.format("FPS: %.0f", fps))
        local okPing, ping = pcall(function() return player:GetNetworkPing()*1000 end)
        pingLabel:SetText(okPing and string.format("Network ping (one-way): %.0f ms", ping) or "Ping: unavailable")
        local okMem, mem = pcall(function() return statsService:GetTotalMemoryUsageMb() end)
        memLabel:SetText(okMem and string.format("Memory: %.0f MB", mem) or "Memory: unavailable")
        eggLabel:SetText("Total eggs: "..readStat({"Total Eggs", "TotalEggs", "Eggs Hatched", "EggsHatched", "Eggs"}))
        bubbleLabel:SetText("Total bubbles: "..readStat({"Total Bubbles", "TotalBubbles", "Bubbles Blown", "BubblesBlown"}))
        sessionLabel:SetText("Session eggs: "..sessionEggs)
        for _, name in ipairs(rarityNames) do rarityLabels[name]:SetText(name .. ": " .. counts[name]) end
        rateLabel:SetText(string.format("Eggs/min: %.1f", sessionEggs*60/elapsed))
        timeLabel:SetText(string.format("Session: %02d:%02d:%02d", math.floor(elapsed/3600), math.floor(elapsed/60)%60, math.floor(elapsed)%60))
        renderLabel:SetText("3D rendering: "..(renderOff and "Off" or "On"))
    end
end)
Perf:AddLabel("Set options before applying. Rejoin to restore removed visuals.", true)
Perf:AddButton({Text="Apply optimisations", Func=function()
    if optimized then Library:Notify("Already applied. Rejoin to fully reset.", 4); return end
    optimized=true
    safely(applyOptimisations)
end})
Notify:AddInput("Webhook", {Text="Discord webhook URL", Default="", Finished=false, Callback=function(v)
    local newUrl = tostring(v or ""):match("^%s*(.-)%s*$")
    if newUrl ~= url and clearWebhookQueue then clearWebhookQueue() end
    url = newUrl
end})
Notify:AddInput("SecretMentionUserId", {Text="Secret ping Discord user ID", Default="", Finished=true, Callback=function(v)
    secretMentionId = v or ""
    if secretMentionId ~= "" and not validDiscordId(secretMentionId) then
        Library:Notify("Enter a numeric Discord user ID (17–20 digits).", 5)
    end
end})
Notify:AddLabel("Secret hatches of any variant mention this user. Leave blank to disable mentions.", true)
local testingWebhook = false
Notify:AddButton({Text="Test webhook", Func=function()
    if testingWebhook then return end
    testingWebhook = true
    task.spawn(function()
        local ok, reason = postDiscord({content="Onyx webhook test — connection successful."})
        testingWebhook = false
        if alive then Library:Notify(ok and "Test webhook sent successfully!" or ("Test failed: " .. reason), 5) end
    end)
end})
Notify:AddToggle("AllRarities", {Text="All rarities", Default=false, Callback=function(v) allRar=v end})
for _, rarity in ipairs({"Common","Unique","Rare","Epic","Legendary","Secret"}) do
    local key=rarity
    Notify:AddToggle("Rarity_"..key, {Text=key, Default=allowed[key], Callback=function(v) allowed[key]=v end})
end
Notify:AddToggle("NotifierEnabled", {Text="Enable webhook", Default=false, Callback=function(v)
    if v and not notifierConnection then
        local ok,result=safely(startNotifier)
        if not ok then notifyEnabled=false; return end
        notifierConnection=result
    end
    notifyEnabled=v
    if not v and clearWebhookQueue then clearWebhookQueue() end
end})
local SettingsTab = Window:AddTab("Settings", "settings")
local Settings = SettingsTab:AddLeftGroupbox("Interface")
Settings:AddButton({Text="Unload", Func=function() Library:Unload() end})
Library:OnUnload(function()
    alive=false; enabled=false; notifyEnabled=false
    if renderOff then pcall(function() RS:Set3dRenderingEnabled(true) end) end
    hideAllPets=false; hideMap=false
    for part, value in pairs(hidden) do pcall(function() part.LocalTransparencyModifier=value end) end
    if restoreHatch then pcall(restoreHatch) end
    if notifierConnection then notifierConnection:Disconnect() end
    for _, c in ipairs(connections) do c:Disconnect() end
end)

-- Obsidian configuration and theme addons.
local addonBase = "https://raw.githubusercontent.com/deividcomsono/Obsidian/main/addons/"
local function loadAddon(name)
    return loadstring(game:HttpGet(addonBase .. name .. ".lua"))()
end
local okThemes, ThemeManager = safely(function() return loadAddon("ThemeManager") end)
local okConfigs, SaveManager = safely(function() return loadAddon("SaveManager") end)
if okThemes then
    safely(function()
        ThemeManager:SetLibrary(Library)
        ThemeManager:SetFolder("Onyx")
        ThemeManager:ApplyToTab(SettingsTab)
    end)
end
if okConfigs then
    safely(function()
        SaveManager:SetLibrary(Library)
        -- Save all supported UI values, including webhook and activation toggles.
        SaveManager:SetIgnoreIndexes({})
        SaveManager:SetFolder("Onyx/Configs")
        SaveManager:BuildConfigSection(SettingsTab)
        SaveManager:LoadAutoloadConfig()
    end)
end

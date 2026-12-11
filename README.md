-- HollowMoonHub | Combat | v1.9.7
-- Camera-based player targeting.
local VERSION = "1.9.7"
local Players = game:GetService("Players")
local RunService = game:GetService("RunService")
local UIS = game:GetService("UserInputService")
local me = Players.LocalPlayer
assert(me, "Run on the client")
local env = type(getgenv) == "function" and getgenv() or shared
local SESSION = "HollowMoonHub_CombatPractice"
if type(env[SESSION]) == "function" then pcall(env[SESSION]) end
local OasisUI = env.OasisUI_Dev or loadstring(game:HttpGet("https://raw.githubusercontent.com/Mold53/OasisUI/main/dist/OasisUI.lua"))()
local Window = OasisUI:CreateWindow({Title="HollowMoonHub",Subtitle="Combat · v"..VERSION,Folder="HollowMoonHub/RobRush/Practice",Tags={"v"..VERSION},Theme="Sapphire",ToggleKey=Enum.KeyCode.RightShift,CloseAction="Confirm"})
local mobile=UIS.TouchEnabled and not UIS.MouseEnabled and not UIS.KeyboardEnabled
local S={alive=true,aim=false,silent=false,activation=mobile and "Always" or "Hold right mouse",part="Head",priority="Closest to crosshair",fov=150,smooth=.15,range=500,wall=true,lock=true,circle=true,marker=true,color=Color3.fromRGB(140,190,255),thickness=1.5}
local gui=Instance.new("ScreenGui")
gui.Name="HollowMoonHub_CombatOverlay";gui.IgnoreGuiInset=true;gui.ResetOnSpawn=false;gui.Parent=me:WaitForChild("PlayerGui")
local ring=Instance.new("Frame")
ring.Name="FOV";ring.AnchorPoint=Vector2.new(.5,.5);ring.Position=UDim2.fromScale(.5,.5);ring.BackgroundTransparency=1;ring.Visible=false;ring.Parent=gui
local corner=Instance.new("UICorner");corner.CornerRadius=UDim.new(1,0);corner.Parent=ring
local stroke=Instance.new("UIStroke");stroke.Parent=ring
local dot=Instance.new("Frame");dot.Name="CenterDot";dot.AnchorPoint=Vector2.new(.5,.5);dot.Position=UDim2.fromScale(.5,.5);dot.Size=UDim2.fromOffset(4,4);dot.BackgroundColor3=Color3.new(1,1,1);dot.BorderSizePixel=0;dot.Parent=gui
local dotCorner=Instance.new("UICorner");dotCorner.CornerRadius=UDim.new(1,0);dotCorner.Parent=dot
local function clamp(value,old,lo,hi)
    if type(value)~="number" or value~=value then return old end
    return math.clamp(value,lo,hi)
end
local function choice(v,allowed)
    for _,a in ipairs(allowed) do if a==v then return true end end
    return false
end
local modes={"Hold right mouse","Hold Q","Always"}
local parts={"Head","Torso","Closest part"}
local priorities={"Closest to crosshair","Closest distance","Lowest health"}
local function updateFlag(key,v) S[key]=v==true end
local Combat=Window:Tab({Title="Combat",Icon="crosshair"})
local watch=Combat:Section({Title="Combat Status",Side="Left",Icon="activity"})
local status=watch:Label({Text="Status",Value="Disabled"})
local targetLabel=watch:Label({Text="Target",Value="None"})
local partLabel=watch:Label({Text="Configured part",Value="Head"})
local distanceLabel=watch:Label({Text="Configured range",Value="500"})
local activationLabel=watch:Label({Text="Configured activation",Value=S.activation})
local priorityLabel=watch:Label({Text="Configured priority",Value=S.priority})
local smoothLabel=watch:Label({Text="Configured smoothness",Value="0.15 s"})
local checksLabel=watch:Label({Text="Configured checks",Value="Role / Wall / Lock"})
local aim=Combat:Module({Title="Aimbot",Icon="crosshair",Side="Left",Flag="Aimbot",Default=false,
    Description="Camera aiming at players inside the FOV.",Callback=function(v) updateFlag("aim",v) end})
aim:Dropdown({Title="Activation",Values=modes,Default=S.activation,Flag="AimActivation",Callback=function(v) if choice(v,modes) then S.activation=v end end})
aim:Dropdown({Title="Target part",Values=parts,Default=S.part,Flag="AimPart",Callback=function(v) if choice(v,parts) then S.part=v end end})
aim:Slider({Title="FOV",Min=10,Max=500,Step=5,Default=S.fov,Suffix=" px",Flag="AimFov",Callback=function(v) S.fov=clamp(v,S.fov,10,500) end})
aim:Slider({Title="Smoothness",Min=0,Max=1,Step=.01,Default=S.smooth,Suffix=" s",Flag="Smoothness",Callback=function(v) S.smooth=clamp(v,S.smooth,0,1) end})
local settings=aim:Group({Title="Targeting",Icon="target",Opened=true})
settings:Dropdown({Title="Priority",Values=priorities,Default=S.priority,Flag="AimPriority",Callback=function(v) if choice(v,priorities) then S.priority=v end end})
settings:Slider({Title="Max distance",Min=25,Max=1500,Default=S.range,Step=25,Suffix=" studs",Flag="AimDistance",Callback=function(v) S.range=clamp(v,S.range,25,1500) end})
settings:Toggle({Title="Wall check",Default=true,Flag="WallCheck",Callback=function(v) updateFlag("wall",v) end})
settings:Toggle({Title="Target lock",Default=true,Flag="TargetLock",Callback=function(v) updateFlag("lock",v) end})
local silentStatus=watch:Label({Text="Silent Aim",Value="Disabled"})
local silentShotLabel=watch:Label({Text="Redirected shots",Value="0"})
local silentErrorLabel=watch:Label({Text="Silent diagnostics",Value="None"})
local silent=Combat:Module({Title="Silent Aim",Icon="target",Side="Right",Flag="SilentAim",Default=false,Description="Uses shared target settings when firing.",Callback=function(v) S.silent=v==true end})
S.silentLock=false
S.silentChance=100
S.silentPrediction=false
S.silentLead=80
silent:Toggle({Title="Silent target lock",Default=false,Flag="SilentTargetLock",Callback=function(v) S.silentLock=v==true end})
S.silentIgnoreTeam=false
silent:Toggle({Title="Ignore party",Default=false,Flag="SilentIgnoreTeam",Callback=function(v) S.silentIgnoreTeam=v==true end})
silent:Slider({Title="Hit chance",Min=0,Max=100,Step=1,Default=100,Suffix="%",Flag="SilentHitChance",Callback=function(v) S.silentChance=clamp(v,S.silentChance,0,100) end})
silent:Toggle({Title="Motion prediction",Default=false,Flag="SilentPrediction",Callback=function(v) S.silentPrediction=v==true end})
silent:Slider({Title="Prediction lead",Min=0,Max=250,Step=5,Default=80,Suffix=" ms",Flag="SilentLead",Callback=function(v) S.silentLead=clamp(v,S.silentLead,0,250) end})
local visual=Combat:Section({Title="Aim Visuals",Side="Right",Icon="eye"})
visual:Toggle({Title="FOV circle",Default=true,Flag="FovCircle",Callback=function(v) updateFlag("circle",v) end})
visual:Slider({Title="Circle thickness",Min=1,Max=5,Step=.5,Default=S.thickness,Flag="FovThickness",Callback=function(v) S.thickness=clamp(v,S.thickness,1,5) end})
visual:ColorPicker({Title="Circle color",Default=S.color,Flag="FovColor",Callback=function(v) if typeof(v)=="Color3" then S.color=v end end})
visual:Toggle({Title="Center dot",Default=true,Flag="PreviewCenterDot",Callback=function(v) updateFlag("marker",v) end})

local shown={}
local function update(control,value)
    if shown[control]==value then return end
    if pcall(function() control:SetValue(value) end) then shown[control]=value end
end

local target, targetPart
local silentTarget, silentPart
local focused=true
local ray=RaycastParams.new()
ray.FilterType=Enum.RaycastFilterType.Exclude
ray.IgnoreWater=true
local function active()
    if not S.alive or not S.aim or not focused or UIS:GetFocusedTextBox() then return false end
    local character=me.Character
    local humanoid=character and character:FindFirstChildOfClass("Humanoid")
    if not humanoid or humanoid.Health<=0 then return false end
    if S.activation=="Always" then return true end
    if S.activation=="Hold Q" then return UIS:IsKeyDown(Enum.KeyCode.Q) end
    return UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
end
local head={"Head"}
local torso={"UpperTorso","Torso","LowerTorso","HumanoidRootPart"}
local all={"Head","UpperTorso","LowerTorso","Torso","HumanoidRootPart","LeftUpperArm","RightUpperArm","Left Arm","Right Arm","LeftUpperLeg","RightUpperLeg","Left Leg","Right Leg"}
local function canTargetRole(ownRole,otherRole)
    if ownRole=="Police" then return otherRole=="Criminal" end
    if ownRole=="Criminal" then return otherRole=="Criminal" or otherRole=="Police" end
    return false
end
local function candidate(p,cam,isSilent)
    if p==me or p.Parent~=Players then return end
    if isSilent and S.silentIgnoreTeam then
        local ownParty=me:GetAttribute("RRParty")
        local otherParty=p:GetAttribute("RRParty")
        local sameParty=type(ownParty)=="string" and ownParty~="" and type(otherParty)=="string" and otherParty==ownParty
        if not sameParty and (type(ownParty)~="string" or ownParty=="" or type(otherParty)~="string" or otherParty=="") then
            local scripts=me:FindFirstChild("PlayerScripts")
            local peers=scripts and scripts:FindFirstChild("RRPartyPeers")
            sameParty=peers and peers:FindFirstChild(tostring(p.UserId))~=nil or false
        end
        if sameParty then return end
    end
    if not canTargetRole(me:GetAttribute("RRRole"),p:GetAttribute("RRRole")) then return end
    local ch=p.Character
    local hum=ch and ch:FindFirstChildOfClass("Humanoid")
    if not ch or not ch.Parent or not hum or hum.Health<=0 then return end
    local state=ch:GetAttribute("RRState")
    if state=="Knocked" or state=="KO" or state=="Dead" then return end
    local names=S.part=="Head" and head or S.part=="Torso" and torso or all
    local best,bestPixels,bestDistance
    local origin=cam.CFrame.Position
    local center=cam.ViewportSize/2
    for _,name in ipairs(names) do
        local part=ch:FindFirstChild(name)
        if part and part:IsA("BasePart") then
            local distance=(part.Position-origin).Magnitude
            if distance<=S.range then
                local point,onScreen=cam:WorldToViewportPoint(part.Position)
                if onScreen and point.Z>0 then
                    local pixels=(Vector2.new(point.X,point.Y)-center).Magnitude
                    if pixels<=S.fov and (not bestPixels or pixels<bestPixels) then
                        local hit=S.wall and workspace:Raycast(origin,part.Position-origin,ray) or nil
                        if not hit or hit.Instance:IsDescendantOf(ch) then
                            best,bestPixels,bestDistance=part,pixels,distance
                            if S.part=="Torso" then break end
                        end
                    end
                end
            end
        end
    end
    if best then return best,bestPixels,bestDistance,hum.Health end
end
local function selectTarget(cam, isSilent)
    ray.FilterDescendantsInstances=me.Character and {me.Character} or {}
    local previous
    if isSilent then previous=silentTarget else previous=target end
    local lockEnabled=isSilent and S.silentLock or (not isSilent and S.lock)
    if lockEnabled and previous then
        local part=candidate(previous,cam,isSilent)
        if part then
            if isSilent then silentTarget,silentPart=previous,part else target,targetPart=previous,part end
            return previous,part
        end
    end
    local best,bestPart,bestScore,bestPixels
    for _,p in ipairs(Players:GetPlayers()) do
        local part,pixels,distance,health=candidate(p,cam,isSilent)
        if part then
            local score=S.priority=="Closest distance" and distance or S.priority=="Lowest health" and health or pixels
            if not bestScore or score<bestScore or (score==bestScore and pixels<bestPixels) or
                (score==bestScore and pixels==bestPixels and p.UserId<best.UserId) then
                best,bestPart,bestScore,bestPixels=p,part,score,pixels
            end
        end
    end
    if isSilent then silentTarget,silentPart=best,bestPart else target,targetPart=best,bestPart end
    return best,bestPart
end
local silentState="Disabled"
local silentModule,originalShot,shotWrapper
local installing=false
local generation=0
local nextInstall=0
local silentShots=0
local silentDiagnostic="None"
local function uninstallSilent()
    generation=generation+1
    if silentModule and shotWrapper then
        local ok,current=pcall(function() return silentModule.computeShot end)
        if ok and current==shotWrapper then
            local restored=pcall(function() silentModule.computeShot=originalShot end)
            if not restored then silentState="Disabled - restore failed";silentDiagnostic="Could not restore weapon adapter";return end
        end
    end
    silentModule,originalShot,shotWrapper=nil,nil,nil
    silentState="Disabled"
end
local function installSilent()
    if installing or not S.silent or os.clock()<nextInstall then return end
    if shotWrapper then
        local currentOk,current=pcall(function() return silentModule.computeShot end)
        if currentOk and current==shotWrapper then silentState="Ready";return end
        silentState="Adapter replaced";silentDiagnostic="Weapon adapter changed externally";return
    end
    nextInstall=os.clock()+3
    installing=true
    silentState="Loading weapon module"
    local token=generation
    task.spawn(function()
        local ok,mod=pcall(function()
            local root=game:GetService("ReplicatedStorage"):FindFirstChild("RobRushWeapons")
            local module=root and root:FindFirstChild("GunFeel")
            assert(module and module:IsA("ModuleScript"),"GunFeel unavailable")
            return require(module)
        end)
        installing=false
        if not S.alive or not S.silent or token~=generation then return end
        if not ok or type(mod)~="table" or type(mod.computeShot)~="function" then
            silentState="Weapon module unavailable"
            silentDiagnostic=not ok and tostring(mod) or "computeShot not found"
            return
        end
        local original=mod.computeShot
        local function wrapper(config,ground,spread,cameraFrame,aiming,excluded,...)
            if not S.alive or not S.silent or not focused or UIS:GetFocusedTextBox() then return original(config,ground,spread,cameraFrame,aiming,excluded,...) end
            if S.silentChance<=0 or (S.silentChance<100 and math.random()*100>=S.silentChance) then
                return original(config,ground,spread,cameraFrame,aiming,excluded,...)
            end
            local okFrame,redirect=pcall(function()
                local cam=workspace.CurrentCamera
                if not cam or typeof(cameraFrame)~="CFrame" then return nil end
                local character=me.Character
                local h=character and character:FindFirstChildOfClass("Humanoid")
                if not h or h.Health<=0 then return nil end
                local selected,part=selectTarget(cam,true)
                if not part or not selected or part.Parent~=selected.Character then return nil end
                local origin=cameraFrame.Position
                local position=part.Position
                if S.silentPrediction then
                    local displacement=part.AssemblyLinearVelocity*(S.silentLead/1000)
                    if displacement.Magnitude>30 then displacement=displacement.Unit*30 end
                    position=position+displacement
                end
                if (position-origin).Magnitude<.001 then return nil end
                return CFrame.lookAt(origin,position)
            end)
            if not okFrame then silentDiagnostic="Target selection error: "..tostring(redirect) end
            if okFrame and redirect then silentShots=silentShots+1 end
            return original(config,ground,spread,okFrame and redirect or cameraFrame,aiming,excluded,...)
        end
        local installed=pcall(function() mod.computeShot=wrapper end)
        if installed and mod.computeShot==wrapper then
            silentModule,originalShot,shotWrapper=mod,original,wrapper
            silentState="Ready"
            silentDiagnostic="Adapter installed; waiting for shots"
        else
            silentState="Weapon module is read-only"
            silentDiagnostic="computeShot could not be replaced"
        end
    end)
end
local focusLost=UIS.WindowFocusReleased:Connect(function() focused=false;target=nil;targetPart=nil;silentTarget=nil;silentPart=nil end)
local focusGained=UIS.WindowFocused:Connect(function() focused=true end)
local removing=Players.PlayerRemoving:Connect(function(p) if target==p then target=nil;targetPart=nil end;if silentTarget==p then silentTarget=nil;silentPart=nil end end)
local renderName="HollowMoonHub_CombatAimCamera"
RunService:BindToRenderStep(renderName,Enum.RenderPriority.Camera.Value+2,function(dt)
    if not active() then return end
    local cam=workspace.CurrentCamera
    local part=targetPart
    local ch=target and target.Character
    local hum=ch and ch:FindFirstChildOfClass("Humanoid")
    if not cam or not part or not ch or part.Parent~=ch or not hum or hum.Health<=0 then return end
    local cf=cam.CFrame
    if (part.Position-cf.Position).Magnitude>.001 then
        local alpha=S.smooth<=0 and 1 or 1-math.exp(-math.min(dt,.1)/math.max(.01,S.smooth))
        cam.CFrame=cf:Lerp(CFrame.lookAt(cf.Position,part.Position),alpha)
    end
end)

local elapsed=0
local scan=0
local silentWasEnabled=false
local connection=RunService.Heartbeat:Connect(function(dt)
    if not S.alive then return end
    if S.silent~=silentWasEnabled then
        silentWasEnabled=S.silent
        if S.silent then installSilent() else uninstallSilent() end
    end
    if S.silent and not shotWrapper and not installing then installSilent() end
    local cam=workspace.CurrentCamera
    local aimActive=active()
    if not aimActive or not cam then target=nil;targetPart=nil end
    if not S.silent or not cam or not focused or UIS:GetFocusedTextBox() then silentTarget=nil;silentPart=nil end
    scan=scan+dt
    if scan>=1/60 and cam then
        scan=0
        if aimActive then selectTarget(cam,false) end
        if S.silent and focused and not UIS:GetFocusedTextBox() then selectTarget(cam,true) end
    end
    ring.Size=UDim2.fromOffset(S.fov*2,S.fov*2)
    ring.Visible=S.circle and (S.aim or S.silent)
    stroke.Color=S.color;stroke.Thickness=S.thickness
    dot.Visible=S.marker and (S.aim or S.silent)
    elapsed=elapsed+dt
    if elapsed<.15 then return end
    elapsed=0
    update(status,not S.aim and "Disabled" or not active() and "Waiting for activation" or target and "Tracking" or "Searching")
    local shownTarget=S.silent and silentTarget or (not S.silent and target or nil)
    update(targetLabel,shownTarget and shownTarget.Name or "None")
    update(silentStatus,silentState)
    update(silentShotLabel,tostring(silentShots))
    update(silentErrorLabel,silentDiagnostic)
    update(partLabel,S.part);update(distanceLabel,tostring(S.range).." studs")
    update(activationLabel,S.activation);update(priorityLabel,S.priority)
    update(smoothLabel,string.format("%.2f s",S.smooth))
    update(checksLabel,"Role filter ON / "..(S.wall and "Wall ON" or "Wall OFF").." / "..(S.lock and "Lock ON" or "Lock OFF"))
end)
-- Player visual overlays
local visualCleanup
local Visuals
 do
    local V={enabled=false,boxes=true,names=true,distance=true,health=true,healthBar=true,team=true,tracer=false,highlight=false,teamCheck=false,teamColors=true,criminal=true,civilian=true,police=true,wallCheck=false,maxDistance=1500,thickness=1.5,textSize=13,color=Color3.fromRGB(150,190,255),fill=75,outline=0,rate=30}
    V.arrows=false;V.skeleton=false;V.weapon=false;V.status=false;V.visibilityColor=false;V.targetHighlight=false;V.threat=false;V.alerts=false;V.alertRange=200;V.playerLimit=30;V.list=false
    V.roleSettings={Criminal={color=Color3.fromRGB(255,65,65),range=1500,labels=true,overlays=true},Civilian={color=Color3.fromRGB(255,255,255),range=1500,labels=true,overlays=true},Police={color=Color3.fromRGB(65,145,255),range=1500,labels=true,overlays=true}}
    Visuals=Window:Tab({Title="Visuals",Icon="eye"})
    local PlayerESP=Visuals:SubTab({Title="Player ESP",Icon="users"})
    local watcher=PlayerESP:Section({Title="ESP Status",Side="Left",Icon="activity"})
    local visualStatus=watcher:Label({Text="Player ESP",Value="Disabled"})
    local visualCount=watcher:Label({Text="Visible players",Value="0"})
    local playerList=watcher:Label({Text="Nearby players",Value="Disabled"})
    local layer=Instance.new("ScreenGui")
    layer.Name="HollowMoonHub_PlayerESP";layer.IgnoreGuiInset=true;layer.ResetOnSpawn=false;layer.DisplayOrder=4;layer.Parent=me:WaitForChild("PlayerGui")
    local records={}
    local function newFrame(parent)
        local f=Instance.new("Frame");f.BorderSizePixel=0;f.BackgroundTransparency=1;f.Visible=false;f.Parent=parent;return f
    end
    local function newLabel(parent)
        local t=Instance.new("TextLabel");t.BackgroundTransparency=1;t.Font=Enum.Font.GothamMedium;t.TextSize=13;t.TextStrokeTransparency=.25;t.TextColor3=Color3.new(1,1,1);t.Visible=false;t.Parent=parent;return t
    end
    local function remove(p)
        local r=records[p]
        if r then r.container:Destroy();r.highlight:Destroy();records[p]=nil end
    end
    local function add(p)
        if p==me or records[p] then return end
        local r={}
        r.container=Instance.new("Frame");r.container.Name=tostring(p.UserId);r.container.BackgroundTransparency=1;r.container.Size=UDim2.fromScale(1,1);r.container.Parent=layer
        r.box=newFrame(r.container);r.border=Instance.new("UIStroke");r.border.Parent=r.box
        r.top=newLabel(r.container);r.bottom=newLabel(r.container);r.arrow=newLabel(r.container);r.bones={}
        for i=1,15 do r.bones[i]=newFrame(r.container) end
        r.bar=newFrame(r.container);r.bar.BackgroundColor3=Color3.new(0,0,0)
        r.fill=newFrame(r.bar)
        r.line=newFrame(r.container)
        r.highlight=Instance.new("Highlight");r.highlight.Name="ESPHighlight";r.highlight.Enabled=false;r.highlight.Parent=layer
        records[p]=r
    end
    local function hide(r)
        for _,bone in ipairs(r.bones) do bone.Visible=false end;r.arrow.Visible=false;r.box.Visible=false;r.top.Visible=false;r.bottom.Visible=false;r.bar.Visible=false;r.fill.Visible=false;r.line.Visible=false;r.highlight.Enabled=false;r.highlight.Adornee=nil
    end
    local function hideAll() for _,r in pairs(records) do hide(r) end end
    local master=PlayerESP:Module({Title="Player ESP",Description="Master switch for player overlays",Side="Left",Flag="ESPEnabled",Default=false,Callback=function(v) V.enabled=v==true;if not V.enabled then hideAll() end end})
    local function toggle(parent,title,key,flag) parent:Toggle({Title=title,Default=V[key],Flag=flag,Callback=function(v) V[key]=v==true end}) end
    toggle(master,"Boxes","boxes","ESPBoxes");toggle(master,"Names","names","ESPNames");toggle(master,"Distance","distance","ESPDistance");toggle(master,"Health text","health","ESPHealthText");toggle(master,"Health bar","healthBar","ESPHealthBar");toggle(master,"Team name","team","ESPTeamName");toggle(master,"Tracers","tracer","ESPTracers");toggle(master,"Highlights","highlight","ESPHighlights")
    local extras=master:Group({Title="Advanced overlays",Icon="eye",Opened=true})
    toggle(extras,"Off-screen arrows","arrows","ESPArrows")
    toggle(extras,"Skeleton","skeleton","ESPSkeleton")
    toggle(extras,"Weapon label","weapon","ESPWeapon")
    toggle(extras,"Status label","status","ESPStatus")
    toggle(extras,"Visibility colors","visibilityColor","ESPVisibilityColor")
    toggle(extras,"Aim target highlight","targetHighlight","ESPAimTarget")
    toggle(extras,"Threat indicators","threat","ESPThreat")
    toggle(extras,"Nearby player watcher","list","ESPPlayerList")
    toggle(extras,"Proximity alerts","alerts","ESPAlerts")
    extras:Slider({Title="Alert distance",Min=25,Max=1000,Step=25,Default=200,Suffix=" studs",Flag="ESPAlertRange",Callback=function(v) V.alertRange=clamp(v,V.alertRange,25,1000) end})
    extras:Slider({Title="Max players",Min=1,Max=100,Step=1,Default=30,Flag="ESPPlayerLimit",Callback=function(v) V.playerLimit=clamp(v,V.playerLimit,1,100) end})
    local filters=master:Group({Title="Filters",Icon="filter",Opened=true})
    toggle(filters,"Ignore teammates","teamCheck","ESPTeamCheck");toggle(filters,"Visible only","wallCheck","ESPVisibleOnly")
    local roles=master:Group({Title="Player roles",Icon="users",Opened=true})
    toggle(roles,"Criminals","criminal","ESPRoleCriminal")
    toggle(roles,"Civilians","civilian","ESPRoleCivilian")
    toggle(roles,"Police","police","ESPRolePolice")
    filters:Slider({Title="Max distance",Min=50,Max=5000,Step=50,Default=1500,Suffix=" studs",Flag="ESPMaxDistance",Callback=function(v) V.maxDistance=clamp(v,V.maxDistance,50,5000) end})
    filters:Slider({Title="Update rate",Min=5,Max=60,Step=5,Default=30,Suffix=" FPS",Flag="ESPUpdateRate",Callback=function(v) V.rate=clamp(v,V.rate,5,60) end})
    local appearance=PlayerESP:Section({Title="ESP Appearance",Side="Right",Icon="palette"})
    toggle(appearance,"Team colors","teamColors","ESPTeamColors")
    appearance:ColorPicker({Title="Color",Default=V.color,Flag="ESPColor",Callback=function(v) if typeof(v)=="Color3" then V.color=v end end})
    appearance:Slider({Title="Box thickness",Min=1,Max=5,Step=.5,Default=1.5,Flag="ESPThickness",Callback=function(v) V.thickness=clamp(v,V.thickness,1,5) end})
    appearance:Slider({Title="Text size",Min=10,Max=24,Step=1,Default=13,Flag="ESPTextSize",Callback=function(v) V.textSize=clamp(v,V.textSize,10,24) end})
    appearance:Slider({Title="Highlight fill transparency",Min=0,Max=100,Step=5,Default=75,Suffix="%",Flag="ESPFill",Callback=function(v) V.fill=clamp(v,V.fill,0,100) end})
    appearance:Slider({Title="Highlight outline transparency",Min=0,Max=100,Step=5,Default=0,Suffix="%",Flag="ESPOutline",Callback=function(v) V.outline=clamp(v,V.outline,0,100) end})
    for _,roleName in ipairs({"Criminal","Civilian","Police"}) do
        local config=V.roleSettings[roleName]
        local group=appearance:Group({Title=roleName.." settings",Opened=false})
        group:ColorPicker({Title="Color",Default=config.color,Flag="ESPRoleColor"..roleName,Callback=function(v) if typeof(v)=="Color3" then config.color=v end end})
        group:Slider({Title="Max distance",Min=50,Max=5000,Step=50,Default=1500,Suffix=" studs",Flag="ESPRoleRange"..roleName,Callback=function(v) config.range=clamp(v,config.range,50,5000) end})
        group:Toggle({Title="Labels",Default=true,Flag="ESPRoleLabels"..roleName,Callback=function(v) config.labels=v==true end})
        group:Toggle({Title="Overlays",Default=true,Flag="ESPRoleOverlays"..roleName,Callback=function(v) config.overlays=v==true end})
    end
    local added=Players.PlayerAdded:Connect(add)
    local removed=Players.PlayerRemoving:Connect(remove)
    for _,p in ipairs(Players:GetPlayers()) do add(p) end
    local params=RaycastParams.new();params.FilterType=Enum.RaycastFilterType.Exclude;params.IgnoreWater=true
    local roleColors={Criminal=V.roleSettings.Criminal.color,Civilian=V.roleSettings.Civilian.color,Police=V.roleSettings.Police.color}
    local alertInside={}
    local r15={{"Head","UpperTorso"},{"UpperTorso","LowerTorso"},{"UpperTorso","LeftUpperArm"},{"LeftUpperArm","LeftLowerArm"},{"LeftLowerArm","LeftHand"},{"UpperTorso","RightUpperArm"},{"RightUpperArm","RightLowerArm"},{"RightLowerArm","RightHand"},{"LowerTorso","LeftUpperLeg"},{"LeftUpperLeg","LeftLowerLeg"},{"LeftLowerLeg","LeftFoot"},{"LowerTorso","RightUpperLeg"},{"RightUpperLeg","RightLowerLeg"},{"RightLowerLeg","RightFoot"}}
    local r6={{"Head","Torso"},{"Torso","Left Arm"},{"Torso","Right Arm"},{"Torso","Left Leg"},{"Torso","Right Leg"}}
    local function line(frame,a,b,tint,thickness)
        local delta=b-a
        frame.AnchorPoint=Vector2.new(.5,.5);frame.Position=UDim2.fromOffset((a.X+b.X)/2,(a.Y+b.Y)/2)
        frame.Size=UDim2.fromOffset(delta.Magnitude,thickness);frame.Rotation=math.deg(math.atan2(delta.Y,delta.X))
        frame.BackgroundColor3=tint;frame.BackgroundTransparency=0;frame.Visible=delta.Magnitude>.1
    end
    local roleKeys={Criminal="criminal",Civilian="civilian",Police="police"}
    local function playerRole(player)
        local role=player:GetAttribute("RRRole")
        if type(role)=="string" then
            local normalized=string.lower(role)
            if normalized=="criminal" then return "Criminal" end
            if normalized=="civilian" then return "Civilian" end
            if normalized=="police" then return "Police" end
        end
        local name=player.Team and string.lower(player.Team.Name) or ""
        if name=="criminal" or name=="criminals" then return "Criminal" end
        if name=="civilian" or name=="civilians" then return "Civilian" end
        if name=="police" then return "Police" end
        return nil
    end
    local clock=0;local watchClock=0;local displayed=0
    local render=RunService.RenderStepped:Connect(function(dt)
        if not V.enabled then return end
        clock=clock+dt;watchClock=watchClock+dt
        if clock<1/V.rate then return end
        clock=0;displayed=0
        local cam=workspace.CurrentCamera
        if not cam then hideAll();return end
        params.FilterDescendantsInstances=me.Character and {me.Character} or {}
        local ordered={}
        for p,r in pairs(records) do
            local character=p.Character;local root=character and character:FindFirstChild("HumanoidRootPart")
            if root and root:IsA("BasePart") then ordered[#ordered+1]={p=p,r=r,d=(root.Position-cam.CFrame.Position).Magnitude} else hide(r) end
        end
        table.sort(ordered,function(a,b) return a.d<b.d end)
        local listRows={}
        for index,entry in ipairs(ordered) do
            local p,r=entry.p,entry.r
            local ch=p.Character
            local humanoid=ch and ch:FindFirstChildOfClass("Humanoid")
            local root=ch and ch:FindFirstChild("HumanoidRootPart")
            local role=playerRole(p)
            local roleEnabled=not role or V[roleKeys[role]]
            local roleConfig=role and V.roleSettings[role]
            local same=V.teamCheck and me.Team~=nil and not me.Neutral and not p.Neutral and p.Team==me.Team
            if not ch or not ch.Parent or not humanoid or humanoid.Health<=0 or not root or not root:IsA("BasePart") or same or not roleEnabled or index>V.playerLimit then hide(r);alertInside[p]=nil
            else
                local dist=(root.Position-cam.CFrame.Position).Magnitude
                local pos,on=cam:WorldToViewportPoint(root.Position)
                local visible=true
                if V.wallCheck or V.visibilityColor then local hit=workspace:Raycast(cam.CFrame.Position,root.Position-cam.CFrame.Position,params);visible=not hit or hit.Instance:IsDescendantOf(ch) end
                local range=math.min(V.maxDistance,roleConfig and roleConfig.range or V.maxDistance)
                if V.alerts and (role=="Criminal" or role=="Police") and dist<=V.alertRange and dist<=range then
                    if not alertInside[p] then
                        alertInside[p]=true
                        pcall(function() OasisUI:Notify({Title="Nearby "..role,Content=p.DisplayName.." · "..math.floor(dist+.5).." studs",Type="Info",Duration=4}) end)
                    end
                else alertInside[p]=nil end
                if V.list and #listRows<8 and dist<=range then listRows[#listRows+1]=string.format("%s · %s · %d st · %d HP",p.Name,role or "Unknown",math.floor(dist+.5),math.floor(humanoid.Health+.5)) end
                if dist>range or (V.wallCheck and not visible) then hide(r)
                elseif not on or pos.Z<=0 then
                    hide(r)
                    if V.arrows then
                        local relative=cam.CFrame:PointToObjectSpace(root.Position)
                        local d=Vector2.new(relative.X,-relative.Y)
                        if d.Magnitude<.001 then d=Vector2.new(0,relative.Z>0 and 1 or -1) end
                        if relative.Z>0 then d=-d end
                        d=d.Unit
                        local half=Vector2.new(math.max(1,cam.ViewportSize.X/2-35),math.max(1,cam.ViewportSize.Y/2-35))
                        local scale=math.min(half.X/math.max(math.abs(d.X),.0001),half.Y/math.max(math.abs(d.Y),.0001))
                        local point=cam.ViewportSize/2+d*scale
                        r.arrow.AnchorPoint=Vector2.new(.5,.5);r.arrow.Position=UDim2.fromOffset(point.X,point.Y);r.arrow.Size=UDim2.fromOffset(28,28);r.arrow.Text="▲";r.arrow.TextSize=20;r.arrow.Rotation=math.deg(math.atan2(d.Y,d.X))+90
                        r.arrow.TextColor3=V.teamColors and (roleConfig and roleConfig.color or p.TeamColor.Color) or V.color;r.arrow.Visible=true
                    end
                else
                    r.arrow.Visible=false
                    local top=cam:WorldToViewportPoint(root.Position+Vector3.new(0,3,0))
                    local bottom=cam:WorldToViewportPoint(root.Position-Vector3.new(0,3.5,0))
                    if top.Z<=0 or bottom.Z<=0 then hide(r) else
                        displayed=displayed+1
                        local h=math.clamp(math.abs(bottom.Y-top.Y),8,cam.ViewportSize.Y*2)
                        local w=h*.55;local x=pos.X-w/2;local y=(top.Y+bottom.Y)/2-h/2
                        local tint=V.teamColors and (roleConfig and roleConfig.color or p.TeamColor.Color) or V.color
                        if V.visibilityColor then tint=visible and Color3.fromRGB(80,235,130) or Color3.fromRGB(255,180,75) end
                        if V.targetHighlight and p==(S.silent and silentTarget or (not S.silent and target or nil)) then tint=Color3.fromRGB(255,225,65) end
                        local showOverlay=not roleConfig or roleConfig.overlays
                        local showLabels=not roleConfig or roleConfig.labels
                        r.box.Position=UDim2.fromOffset(x,y);r.box.Size=UDim2.fromOffset(w,h);r.box.Visible=V.boxes and showOverlay;r.border.Color=tint;r.border.Thickness=V.thickness
                        r.top.Position=UDim2.fromOffset(x-75,y-20);r.top.Size=UDim2.fromOffset(w+150,18);r.top.Text=p.DisplayName..(p.DisplayName~=p.Name and " (@"..p.Name..")" or "");r.top.TextColor3=tint;r.top.TextSize=V.textSize;r.top.Visible=V.names and showLabels
                        local info={}
                        if V.distance then info[#info+1]=string.format("%d st",math.floor(dist+.5)) end
                        if V.health then info[#info+1]=string.format("%d/%d HP",math.floor(humanoid.Health+.5),math.floor(humanoid.MaxHealth+.5)) end
                        if V.team then info[#info+1]=role or (p.Team and p.Team.Name or "Unknown") end
                        local weapon=ch:GetAttribute("Weapon") or p:GetAttribute("Weapon")
                        if V.weapon and type(weapon)=="string" then info[#info+1]=weapon end
                        if V.status then
                            if humanoid.SeatPart then info[#info+1]="In vehicle" end
                            local untilTime=p:GetAttribute("RRDetainedUntil")
                            if type(untilTime)=="number" and untilTime>workspace:GetServerTimeNow() then info[#info+1]="Detained" end
                        end
                        if V.threat then
                            local movement=root.AssemblyLinearVelocity
                            local toward=cam.CFrame.Position-root.Position
                            if dist<=V.alertRange then info[#info+1]="Nearby" end
                            if type(weapon)=="string" and weapon~="Fists" then info[#info+1]="Armed" end
                            if toward.Magnitude>1 and movement:Dot(toward.Unit)>3 then info[#info+1]="Approaching" end
                        end
                        r.bottom.Text=table.concat(info," · ");r.bottom.TextSize=V.textSize;r.bottom.Position=UDim2.fromOffset(x-100,y+h+2);r.bottom.Size=UDim2.fromOffset(w+200,18);r.bottom.Visible=#info>0 and showLabels
                        local hp=math.clamp(humanoid.Health/math.max(humanoid.MaxHealth,1),0,1)
                        r.bar.Position=UDim2.fromOffset(x-7,y);r.bar.Size=UDim2.fromOffset(4,h);r.bar.BackgroundTransparency=0;r.bar.Visible=V.healthBar and showOverlay
                        r.fill.Position=UDim2.new(0,1,1-hp,1);r.fill.Size=UDim2.new(1,-2,hp,-2);r.fill.BackgroundTransparency=0;r.fill.BackgroundColor3=Color3.fromHSV(hp/3,.85,1);r.fill.Visible=V.healthBar and showOverlay
                        local start=Vector2.new(cam.ViewportSize.X/2,cam.ViewportSize.Y);local finish=Vector2.new(pos.X,y+h);local delta=finish-start
                        r.line.AnchorPoint=Vector2.new(.5,.5);r.line.Position=UDim2.fromOffset((start.X+finish.X)/2,(start.Y+finish.Y)/2);r.line.Size=UDim2.fromOffset(delta.Magnitude,V.thickness);r.line.Rotation=math.deg(math.atan2(delta.Y,delta.X));r.line.BackgroundColor3=tint;r.line.BackgroundTransparency=0;r.line.Visible=V.tracer and showOverlay and delta.Magnitude>0
                        local edges=humanoid.RigType==Enum.HumanoidRigType.R6 and r6 or r15
                        for i,bone in ipairs(r.bones) do
                            local edge=edges[i];local a=edge and ch:FindFirstChild(edge[1]);local b=edge and ch:FindFirstChild(edge[2])
                            if V.skeleton and showOverlay and a and b and a:IsA("BasePart") and b:IsA("BasePart") then
                                local ap,ao=cam:WorldToViewportPoint(a.Position);local bp,bo=cam:WorldToViewportPoint(b.Position)
                                if ao and bo and ap.Z>0 and bp.Z>0 then line(bone,Vector2.new(ap.X,ap.Y),Vector2.new(bp.X,bp.Y),tint,V.thickness) else bone.Visible=false end
                            else bone.Visible=false end
                        end
                        r.highlight.Adornee=ch;r.highlight.FillColor=tint;r.highlight.OutlineColor=tint;r.highlight.FillTransparency=V.fill/100;r.highlight.OutlineTransparency=V.outline/100;r.highlight.DepthMode=V.wallCheck and Enum.HighlightDepthMode.Occluded or Enum.HighlightDepthMode.AlwaysOnTop;r.highlight.Enabled=(V.highlight or (V.targetHighlight and p==(S.silent and silentTarget or (not S.silent and target or nil)))) and showOverlay
                    end
                end
            end
        end
        if watchClock>=.25 then watchClock=0;update(visualStatus,"Enabled");update(visualCount,tostring(displayed));update(playerList,V.list and (#listRows>0 and table.concat(listRows," | ") or "No players") or "Disabled") end
    end)
    local statusHeartbeat=RunService.Heartbeat:Connect(function()
        if not V.enabled then update(visualStatus,"Disabled");update(visualCount,"0");update(playerList,"Disabled");table.clear(alertInside) end
    end)
    visualCleanup=function()
        render:Disconnect();statusHeartbeat:Disconnect();added:Disconnect();removed:Disconnect()
        for p in pairs(records) do remove(p) end
        layer:Destroy()
    end
 end

-- Player interaction controls
local playerCleanup
do
    local PlayerTab=Window:Tab({Title="Player",Icon="user"})
    local Interactions=PlayerTab:SubTab({Title="Misc",Icon="wrench"})
    local watcher=Interactions:Section({Title="Interaction Status",Side="Left",Icon="activity"})
    local interactStatus=watcher:Label({Text="Press-once hold",Value="Disabled"})
    local promptStatus=watcher:Label({Text="Interaction",Value="None"})
    local Cop=PlayerTab:SubTab({Title="Cop",Icon="shield"})
    local copWatch=Cop:Section({Title="Cop Status",Side="Left",Icon="activity"})
    local copStatus=copWatch:Label({Text="Activity",Value="Disabled"})
    local copDetail=copWatch:Label({Text="Prompt",Value="None"})
    local Criminal=PlayerTab:SubTab({Title="Criminal",Icon="user"})
    local criminalInfo=Criminal:Section({Title="Criminal Status",Side="Left",Icon="activity"})
    local criminalStatus=criminalInfo:Label({Text="Activity",Value="Disabled"})
    local criminalPrompt=criminalInfo:Label({Text="Prompt",Value="None"})
    local P={alive=true,press=false,arrest=false,confiscate=false,refill=false,steal=false}
    P.crime={cash=false,stash=false,take=false,search=false,breaking=false,cargo=false,lockpick=false,drill=false,hack=false,alarm=false,breach=false,placecargo=false}
    local PPS=game:GetService("ProximityPromptService")
    local visible={}
    local retry={}
    local activeHold
    local requested
    local statusMessage="Waiting for a prompt"
    local combatPauseUntil=0
    local function combatPaused()
        return os.clock()<combatPauseUntil or UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton1) or UIS:IsMouseButtonPressed(Enum.UserInputType.MouseButton2)
    end
    local function promptInView(prompt)
        local parent=prompt.Parent
        local position=parent and (parent:IsA("Attachment") and parent.WorldPosition or (parent:IsA("BasePart") and parent.Position or nil))
        local cam=workspace.CurrentCamera
        if not cam or not position then return false end
        local point,onScreen=cam:WorldToViewportPoint(position)
        if not onScreen or point.Z<=0 then return false end
        local size=cam.ViewportSize
        return math.abs(point.X-size.X/2)<=size.X*.38 and math.abs(point.Y-size.Y/2)<=size.Y*.38
    end
    local connections={}
    local names={RRArrest="arrest",RRImprison="arrest",RRBagArrest="confiscate",RRPileArrest="confiscate",RRCargoArrest="confiscate",RRTrunkArrest="confiscate",RRVanArrest="confiscate",RRRefillAmmo="refill"}
    local function stopHold()
        local hold=activeHold
        activeHold=nil
        if hold then pcall(function() hold.prompt:InputHoldEnd() end) end
    end
    local function isAvailable(prompt)
        return visible[prompt] and prompt.Parent and prompt.Enabled and prompt.MaxActivationDistance>0
    end
    local function isCop() return me:GetAttribute("RRRole")=="Police" end
    local function isCriminal() return me:GetAttribute("RRRole")=="Criminal" end
    local function allowed(kind)
        if kind=="criminal" then
            if not isCriminal() then return false end
            if P.steal then return true end
            for _,enabled in pairs(P.crime) do if enabled then return true end end
            return false
        end
        return P[kind]==true and isCop()
    end
    local stealActions={Steal=true,Take=true,["Take Cash"]=true,Search=true,Break=true}
    local function isStealPrompt(prompt)
        local action=prompt.ActionText
        return (prompt.Name=="RRLootPrompt" and stealActions[action]==true)
            or (prompt.Name=="RRCargoPrompt" and action=="Take Cargo")
            or (prompt.Name=="RRAccessTake" and action=="Steal")
    end
    local function criminalPromptEnabled(prompt)
        if P.steal and isStealPrompt(prompt) then return true end
        local n,a,o=prompt.Name,prompt.ActionText,string.lower(prompt.ObjectText or "")
        local C=P.crime
        if n=="RRLootPrompt" then
            if C.cash and (a=="Take Cash" or ((a=="Take" or a=="Steal") and string.find(o,"cash",1,true))) then return true end
            return (C.take and a=="Take") or (C.search and a=="Search") or (C.breaking and a=="Break")
        end
        if C.stash and n=="RRStashTake" and a=="Take Cash" then return true end
        if C.take and n=="RRAccessTake" and a=="Steal" then return true end
        if C.cargo and n=="RRCargoPrompt" and a=="Take Cargo" then return true end
        if C.lockpick and n=="RRDoorPick" and a=="Lockpick Quietly" then return true end
        if C.drill and ((n=="RRDrill" and a=="Place Mini Drill") or (n=="RRVaultDrill" and a=="Place Drill")) then return true end
        if C.hack and n=="RRHack" and a=="Hack" then return true end
        if C.alarm and n=="RRAlarmDisable" and a=="Break" then return true end
        if C.breach and ((n=="RRTrunkBreach" and a=="Breach") or (n=="RRAccessGet" and a=="Breach Console")) then return true end
        if C.placecargo and (n=="RRTrunkPrompt" or n=="RRVanPrompt") and a=="Place Cargo" then return true end
        return false
    end
    local function startHold(prompt,kind)
        if activeHold or not isAvailable(prompt) then return false end
        local duration=math.max(0,tonumber(prompt.HoldDuration) or 0)
        activeHold={prompt=prompt,kind=kind,deadline=os.clock()+duration+0.35}
        statusMessage="Holding "..prompt.Name
        local ok,err=pcall(function() prompt:InputHoldBegin() end)
        if not ok then activeHold=nil;statusMessage="Hold failed: "..tostring(err);retry[prompt]=os.clock()+3;return false end
        return true
    end
    local function choose(predicate)
        local best,bestDistance
        local character=me.Character
        local root=character and character:FindFirstChild("HumanoidRootPart")
        for prompt in pairs(visible) do
            if isAvailable(prompt) and predicate(prompt) then
                local parent=prompt.Parent
                local pos=parent:IsA("Attachment") and parent.WorldPosition or (parent:IsA("BasePart") and parent.Position or nil)
                local distance=(root and pos) and (root.Position-pos).Magnitude or math.huge
                if not best or distance<bestDistance then best,bestDistance=prompt,distance end
            end
        end
        return best
    end
    Interactions:Module({Title="Press Once to Hold",Side="Left",Flag="PressOnceHold",Default=false,
        Description="Press and release E to continue the visible interaction hold.",Callback=function(v) P.press=v==true;if not P.press and activeHold and activeHold.kind=="manual" then stopHold() end end})
    Cop:Module({Title="Auto Arrest + Imprison",Side="Left",Flag="CopAutoArrest",Default=false,
        Description="Holds nearby arrest and imprison prompts when they appear.",Callback=function(v) P.arrest=v==true end})
    Cop:Module({Title="Auto Confiscate",Side="Left",Flag="CopAutoConfiscate",Default=false,
        Description="Holds nearby confiscate prompts for bags, cargo, cash and vehicles.",Callback=function(v) P.confiscate=v==true end})
    Cop:Module({Title="Auto Refill Ammo at Trunk",Side="Right",Flag="CopAutoRefill",Default=false,
        Description="Holds the nearby trunk Refill Ammo prompt.",Callback=function(v) P.refill=v==true end})
    Criminal:Module({Title="Auto Steal",Side="Left",Flag="CriminalAutoSteal",Default=false,
        Description="Uses nearby steal, take, search, break and cargo prompts.",Callback=function(v) P.steal=v==true end})
    local crimeControls={
        {"Auto Take Cash","cash","CriminalTakeCash","Takes nearby cash pile prompts."},
        {"Auto Take Stashed Cash","stash","CriminalTakeStash","Takes cash from nearby cash stashes."},
        {"Auto Take Items","take","CriminalTakeItems","Takes nearby items and exhibit prompts."},
        {"Auto Search","search","CriminalSearch","Searches nearby containers."},
        {"Auto Break Loot","breaking","CriminalBreakLoot","Breaks nearby loot objects."},
        {"Auto Take Cargo","cargo","CriminalTakeCargo","Takes nearby cargo."},
        {"Auto Lockpick","lockpick","CriminalLockpick","Uses nearby quiet lockpick prompts."},
        {"Auto Place Drill","drill","CriminalDrill","Uses nearby drill placement prompts."},
        {"Auto Hack","hack","CriminalHack","Uses nearby hack prompts."},
        {"Auto Disable Alarm","alarm","CriminalAlarm","Uses nearby alarm break prompts."},
        {"Auto Breach","breach","CriminalBreach","Uses nearby trunk and console breach prompts."},
        {"Auto Place Cargo","placecargo","CriminalPlaceCargo","Places carried cargo at nearby trunks or vans."},
    }
    local lootControls=Criminal:Section({Title="Loot & Cargo",Side="Left",Icon="package"})
    local heistControls=Criminal:Section({Title="Heist Tools",Side="Right",Icon="wrench"})
    for index,definition in ipairs(crimeControls) do
        local key=definition[2]
        local section=(index<=6 or key=="placecargo") and lootControls or heistControls
        section:Toggle({Title=definition[1],Flag=definition[3],Default=false,Description=definition[4],Callback=function(v) P.crime[key]=v==true end})
    end
    connections[#connections+1]=PPS.PromptShown:Connect(function(prompt) visible[prompt]=true end)
    connections[#connections+1]=PPS.PromptHidden:Connect(function(prompt)
        visible[prompt]=nil;retry[prompt]=nil
        if requested==prompt then requested=nil end
        if activeHold and activeHold.prompt==prompt then stopHold() end
    end)
    connections[#connections+1]=PPS.PromptTriggered:Connect(function(prompt,player)
        if (not player or player==me) and activeHold and activeHold.prompt==prompt then
            retry[prompt]=os.clock()+2
            statusMessage="Triggered "..prompt.Name
            stopHold()
        end
    end)
    connections[#connections+1]=UIS.InputBegan:Connect(function(input,processed)
        if not processed and (input.UserInputType==Enum.UserInputType.MouseButton1 or input.UserInputType==Enum.UserInputType.MouseButton2) then
            combatPauseUntil=os.clock()+0.75
            if activeHold and activeHold.kind=="criminal" then stopHold();statusMessage="Paused for combat" end
        end
        if not P.press or input.KeyCode~=Enum.KeyCode.E or UIS:GetFocusedTextBox() then return end
        requested=choose(function(prompt) return prompt.KeyboardKeyCode==Enum.KeyCode.E end)
    end)
    connections[#connections+1]=UIS.InputEnded:Connect(function(input)
        if input.KeyCode~=Enum.KeyCode.E then return end
        local prompt=requested;requested=nil
        if P.press and prompt and not activeHold then
            task.defer(function() if P.alive and P.press and isAvailable(prompt) then startHold(prompt,"manual") end end)
        end
    end)
    local elapsed=0
    connections[#connections+1]=RunService.Heartbeat:Connect(function(dt)
        local now=os.clock()
        if activeHold then
            local h=activeHold
            if not isAvailable(h.prompt) or (h.kind~="manual" and (not allowed(h.kind) or (h.kind=="criminal" and (not criminalPromptEnabled(h.prompt) or combatPaused() or not promptInView(h.prompt))))) or (h.kind=="manual" and not P.press) then
                stopHold();statusMessage=combatPaused() and "Paused for combat" or "Hold cancelled"
            elseif now>=h.deadline then
                retry[h.prompt]=now+2;stopHold();statusMessage="Hold finished; awaiting game response"
            end
        end
        elapsed=elapsed+dt;if elapsed<.2 then return end;elapsed=0
        if not activeHold and isCop() and (P.arrest or P.confiscate or P.refill) then
            for _,kind in ipairs({"arrest","confiscate","refill"}) do
                if P[kind] then
                    local prompt=choose(function(p) return names[p.Name]==kind and (retry[p] or 0)<=now end)
                    if prompt and startHold(prompt,kind) then break end
                end
            end
        end
        if not activeHold and allowed("criminal") and not combatPaused() then
            local prompt=choose(function(p) return criminalPromptEnabled(p) and promptInView(p) and (retry[p] or 0)<=now end)
            if prompt then startHold(prompt,"criminal") end
        end
        local criminalOn=P.steal
        if not criminalOn then for _,on in pairs(P.crime) do if on then criminalOn=true;break end end end
        update(criminalStatus,not criminalOn and "Disabled" or (not isCriminal() and "Waiting for Criminal role" or (combatPaused() and "Paused for combat" or statusMessage)))
        update(criminalPrompt,activeHold and activeHold.kind=="criminal" and (activeHold.prompt.ActionText.." ("..activeHold.prompt.Name..")") or "None")
        update(interactStatus,P.press and "Enabled" or "Disabled")
        update(promptStatus,activeHold and (activeHold.prompt.ActionText.." ("..activeHold.prompt.Name..")") or "None")
        local enabled=P.arrest or P.confiscate or P.refill
        update(copStatus,not enabled and "Disabled" or (not isCop() and "Waiting for Police role" or statusMessage))
        update(copDetail,activeHold and activeHold.kind~="manual" and activeHold.kind~="criminal" and activeHold.prompt.Name or "None")
    end)
    playerCleanup=function()
        if not P.alive then return end
        P.alive=false;requested=nil;stopHold()
        for _,connection in ipairs(connections) do connection:Disconnect() end
        table.clear(visible);table.clear(retry)
    end
    do
        local D={alive=true,distance=10,active=nil}
        local panel=Interactions:Section({Title="Forward Dash",Side="Right",Icon="zap"})
        local dashStatus=panel:Label({Text="Dash",Value="Ready"})
        panel:Slider({Title="Distance",Min=1,Max=20,Step=1,Default=10,Suffix=" studs",Flag="DashDistance",Callback=function(v) D.distance=clamp(v,D.distance,1,20) end})
        local function stopDash()
            local dash=D.active;D.active=nil
            if dash then
                for part,original in pairs(dash.walls) do
                    pcall(function() if part.Parent and not part.CanCollide then part.CanCollide=original end end)
                end
            end
            if dash and dash.root.Parent then
                local velocity=dash.root.AssemblyLinearVelocity
                local current=Vector3.new(velocity.X,0,velocity.Z)
                if (current-dash.lastVelocity).Magnitude<5 then dash.root.AssemblyLinearVelocity=Vector3.new(0,velocity.Y,0) end
            end
        end
        local function beginDash()
            if not D.alive or D.active or UIS:GetFocusedTextBox() then return end
            local character=me.Character
            local root=character and character:FindFirstChild("HumanoidRootPart")
            local humanoid=character and character:FindFirstChildOfClass("Humanoid")
            local camera=workspace.CurrentCamera
            if not root or not humanoid or humanoid.Health<=0 or not camera then return end
            local look=camera.CFrame.LookVector
            local horizontal=Vector3.new(look.X,0,look.Z)
            if horizontal.Magnitude<0.01 then return end
            local direction=horizontal.Unit
            local speed=D.distance/.2
            local dash={root=root,character=character,start=root.Position,direction=direction,distance=D.distance,speed=speed,untilTime=os.clock()+.3,lastVelocity=direction*speed,walls={}}
            D.active=dash
            local overlap=OverlapParams.new()
            overlap.FilterType=Enum.RaycastFilterType.Exclude
            overlap.FilterDescendantsInstances={character}
            overlap.RespectCanCollide=true
            local start=root.Position
            local center=start+direction*(D.distance/2)
            local bounds=CFrame.lookAt(center,center+direction)
            local ok,parts=pcall(function() return workspace:GetPartBoundsInBox(bounds,Vector3.new(3,3,D.distance+2),overlap) end)
            if not ok then D.active=nil;update(dashStatus,"Path scan unavailable");return end
            for _,part in ipairs(parts) do
                local model=part:FindFirstAncestorOfClass("Model")
                local belongsToCharacter=model and model:FindFirstChildOfClass("Humanoid")
                local belowFeet=part.Position.Y+part.Size.Y/2<start.Y-1.5
                if part:IsA("BasePart") and part.CanCollide and not belongsToCharacter and not belowFeet then
                    local success=pcall(function() part.CanCollide=false end)
                    if success then dash.walls[part]=true end
                end
            end
            local velocity=root.AssemblyLinearVelocity
            root.AssemblyLinearVelocity=Vector3.new(direction.X*speed,velocity.Y,direction.Z*speed)
        end
        panel:Keybind({Title="Dash key",Default=Enum.KeyCode.X,Mode="Always",Modes={"Always"},Flag="DashKey",Callback=beginDash})
        local heartbeat=RunService.Heartbeat:Connect(function()
            local dash=D.active
            if not dash then update(dashStatus,"Ready");return end
            local root=dash.root
            local humanoid=dash.character:FindFirstChildOfClass("Humanoid")
            if me.Character~=dash.character or not root.Parent or not humanoid or humanoid.Health<=0 then stopDash();return end
            local delta=root.Position-dash.start
            local travelled=Vector3.new(delta.X,0,delta.Z):Dot(dash.direction)
            local remaining=dash.distance-travelled
            if remaining<=0.3 or os.clock()>=dash.untilTime then stopDash();update(dashStatus,"Ready");return end
            local velocity=root.AssemblyLinearVelocity
            root.AssemblyLinearVelocity=Vector3.new(dash.lastVelocity.X,velocity.Y,dash.lastVelocity.Z)
            update(dashStatus,"Dashing")
        end)
        local previous=playerCleanup
        playerCleanup=function() D.alive=false;heartbeat:Disconnect();stopDash();previous() end
    end
    do
        local A={alive=true,enabled=false,installing=false,nextAttempt=0,status="Disabled"}
        local pad,original,wrapper
        local sprintStatus=watcher:Label({Text="Auto sprint",Value="Disabled"})
        local function restore()
            if pad and wrapper then
                local ok,current=pcall(function() return pad.sprinting end)
                if ok and current==wrapper then
                    local restored=pcall(function() pad.sprinting=original end)
                    if not restored then A.status="Could not restore";return false end
                end
            end
            pad=nil;original=nil;wrapper=nil
            return true
        end
        local function install()
            if A.installing or os.clock()<A.nextAttempt then return end
            A.installing=true;A.nextAttempt=os.clock()+3;A.status="Loading sprint controller"
            task.spawn(function()
                local ok,module=pcall(function()
                    local source=game:GetService("ReplicatedStorage"):FindFirstChild("RR_Pad")
                    assert(source and source:IsA("ModuleScript"),"RR_Pad unavailable")
                    return require(source)
                end)
                A.installing=false
                if not A.alive or not A.enabled then return end
                if not ok or type(module)~="table" or type(module.sprinting)~="function" then
                    A.status="Sprint controller unavailable";return
                end
                local previous=module.sprinting
                local function replacement(...)
                    if A.alive and A.enabled then return true end
                    return previous(...)
                end
                local installed=pcall(function() module.sprinting=replacement end)
                if installed and module.sprinting==replacement then
                    pad=module;original=previous;wrapper=replacement;A.status="Enabled"
                else A.status="Sprint controller is read-only" end
            end)
        end
        Interactions:Module({Title="Auto Sprint",Side="Left",Flag="PlayerAutoSprint",Default=false,
            Description="Requests sprint automatically while moving.",Callback=function(v)
                A.enabled=v==true
                if not A.enabled then if restore() then A.status="Disabled" end else A.nextAttempt=0 end
            end})
        local elapsed=0
        local heartbeat=RunService.Heartbeat:Connect(function(dt)
            if A.enabled then
                if not pad then install()
                elseif pad.sprinting~=wrapper then A.status="Sprint controller changed" end
            end
            elapsed=elapsed+dt
            if elapsed>=.25 then elapsed=0;update(sprintStatus,A.status) end
        end)
        local previousCleanup=playerCleanup
        playerCleanup=function() A.alive=false;A.enabled=false;heartbeat:Disconnect();restore();previousCleanup() end
    end
    -- Open-container loot is supplied by Inventory's container event.
    do
        local A={alive=true,enabled=false,selected={},node=nil,cells=nil,pending=nil,blocked=false,message="Disabled"}
        local labels={"Tier 1 - Gray","Tier 2 - Green","Tier 3 - Blue","Tier 4 - Purple","Tier 5 - Gold","Tier 6 - Red"}
        local lookup={};for i,label in ipairs(labels) do lookup[label]=i;A.selected[i]=true end
        local lootStatus=criminalInfo:Label({Text="Auto loot",Value="Disabled"})
        local lootDetail=criminalInfo:Label({Text="Container",Value="None"})
        local control=Criminal:Module({Title="Auto Pick Up Loot",Side="Right",Flag="CriminalAutoLoot",Default=false,
            Description="Takes selected rarities from a container you open.",Callback=function(v)
                A.enabled=v==true;A.pending=nil;A.blocked=false;A.message=A.enabled and "Open a container" or "Disabled"
            end})
        control:Dropdown({Title="Loot rarities",Multi=true,Values=labels,Default=labels,Flag="CriminalLootRarities",Callback=function(v)
            if type(v)~="table" then return end
            local chosen={}
            for key,value in pairs(v) do
                local name=type(value)=="string" and value or (value==true and key or nil)
                if lookup[name] then chosen[lookup[name]]=true end
            end
            A.selected=chosen;A.pending=nil
        end})
        local inv,loot,invConnection,guiConnection
        local function clearContainer()
            A.node=nil;A.cells=nil;A.encoded=nil;A.pending=nil;A.blocked=false
        end
        local function bindGui()
            local pg=me:FindFirstChildOfClass("PlayerGui")
            local ui=pg and pg:FindFirstChild("RRInventory")
            if ui and ui~=A.ui then
                if guiConnection then guiConnection:Disconnect() end
                A.ui=ui
                guiConnection=ui:GetPropertyChangedSignal("Enabled"):Connect(function() if not ui.Enabled then clearContainer() end end)
            end
            return ui
        end
        task.spawn(function()
            local ok,err=pcall(function()
                local folder=game:GetService("ReplicatedStorage"):WaitForChild("RobRushCharacter",15)
                assert(folder,"RobRushCharacter unavailable")
                local remote=folder:WaitForChild("Inventory",15)
                local module=folder:WaitForChild("Loot",15)
                assert(remote and module,"Inventory or Loot unavailable")
                local data=require(module)
                assert(type(data)=="table" and type(data.decode)=="function" and type(data.ITEMS)=="table","Loot data unavailable")
                if not A.alive then return end
                loot=data;inv=remote
                invConnection=inv.OnClientEvent:Connect(function(kind,node,metadata,encoded)
                    if kind=="container" and typeof(node)=="Instance" then
                        if type(encoded)=="string" then
                            if A.node~=node and type(metadata)~="table" then return end
                            local decoded,cells=pcall(loot.decode,encoded)
                            if not decoded or type(cells)~="table" then A.message="Could not read container";return end
                            if A.node~=node then A.pending=nil;A.blocked=false end
                            A.node=node;A.cells=cells;A.encoded=encoded
                            if A.pending and (cells[A.pending.slot]~=A.pending.item or encoded~=A.pending.encoded) then A.pending=nil end
                            A.message="Container open"
                            bindGui()
                        elseif A.node==node then clearContainer() end
                    elseif kind=="full" then
                        A.pending=nil;A.blocked=true;A.message="Bag full"
                    elseif kind=="trader" or kind=="fence" then clearContainer() end
                end)
            end)
            if not ok and A.alive then A.message="Unavailable: "..tostring(err) end
        end)
        local tickTime=0
        local heartbeat=RunService.Heartbeat:Connect(function(dt)
            tickTime=tickTime+dt;if tickTime<.25 then return end;tickTime=0
            local ui=bindGui()
            if A.node and (not A.node.Parent or (ui and not ui.Enabled)) then clearContainer() end
            if A.enabled and combatPaused() then A.message="Paused for combat" end
            if A.enabled and not combatPaused() and not A.blocked and inv and loot and A.node and A.cells and ui and ui.Enabled then
                local ch=me.Character;local root=ch and ch:FindFirstChild("HumanoidRootPart")
                local hum=ch and ch:FindFirstChildOfClass("Humanoid")
                local node=A.node
                local nearby=root and node:IsA("BasePart") and (root.Position-node.Position).Magnitude<=12+node.Size.Magnitude/2
                if not nearby or not hum or hum.Health<=0 or ch:GetAttribute("RRState")~=nil then
                    clearContainer();A.message="Container out of range"
                else
                    if A.pending and os.clock()-A.pending.time>=2 then
                        if A.pending.attempts>=3 then A.blocked=true;A.message="No pickup confirmation" else
                            A.pending.attempts=A.pending.attempts+1;A.pending.time=os.clock()
                            local ok=pcall(function() inv:FireServer("take",node,A.pending.slot) end)
                            if not ok then A.blocked=true;A.message="Pickup failed" end
                        end
                    end
                    if not A.pending and not A.blocked then
                        local slots={};for slot in pairs(A.cells) do if type(slot)=="number" then slots[#slots+1]=slot end end;table.sort(slots)
                        local found=false
                        for _,slot in ipairs(slots) do
                            local item=A.cells[slot];local details=loot.ITEMS[item]
                            if details and A.selected[details.rarity] then
                                found=true;A.pending={slot=slot,item=item,encoded=A.encoded,time=os.clock(),attempts=1}
                                local ok=pcall(function() inv:FireServer("take",node,slot) end)
                                if not ok then A.pending=nil;A.blocked=true;A.message="Pickup failed" else A.message="Taking "..tostring(details.name or item) end
                                break
                            end
                        end
                        if not found then A.message="No selected loot" end
                    end
                end
            end
            update(lootStatus,A.enabled and A.message or "Disabled")
            update(lootDetail,A.node and A.node.Name or "None")
        end)
        local previous=playerCleanup
        playerCleanup=function()
            A.alive=false;heartbeat:Disconnect()
            if invConnection then invConnection:Disconnect() end
            if guiConnection then guiConnection:Disconnect() end
            clearContainer();previous()
        end
    end
    do
        local E={alive=true,enabled=false,selected={},ignored={},node=nil,pending=nil,blocked=false,status="Disabled",openAt=0}
        local tiers={"Tier 1 - Gray","Tier 2 - Green","Tier 3 - Blue","Tier 4 - Purple","Tier 5 - Gold","Tier 6 - Red"}
        local tierIndex={};for i,label in ipairs(tiers) do tierIndex[label]=i;E.selected[i]=true end
        local ignores={"Guns","Ammo","Armor","Bags","Belts","Medicine","Grenades","Tools","Car Parts","Helicopter Keys","Other Gear"}
        for _,label in ipairs(ignores) do E.ignored[label]=true end
        local category={ ["Assault Rifle"]="Guns",["Submachine Gun"]="Guns",Shotgun="Guns",Pistol="Guns",Ammo="Ammo",Armor="Armor",Bag="Bags",Belt="Belts",Medicine="Medicine",Grenade="Grenades",Tool="Tools",["Car Part"]="Car Parts",["Helicopter Key"]="Helicopter Keys" }
        local function canSellCamera(id,item)
            local camera=type(id)=="string" and id:match("^action_camera_%d+_")~=nil
            camera=camera or item.fill=="camera"
            if not camera then return true end
            return item.full==true
        end
        local function selectedMap(value,map)
            if type(value)~="table" then return nil end
            local result={}
            for key,v in pairs(value) do
                local name=type(v)=="string" and v or (v==true and key or nil)
                local mapped=name and map[name]
                if mapped then result[mapped]=true end
            end
            return result
        end
        local ignoreIndex={};for _,name in ipairs(ignores) do ignoreIndex[name]=name end
        local status=criminalInfo:Label({Text="Auto sell",Value="Disabled"})
        local card=Criminal:Module({Title="Auto Sell at Exchanger",Side="Right",Flag="CriminalAutoSell",Default=false,
            Description="Sells selected bag items while the money exchanger is open.",Callback=function(v)
                E.enabled=v==true;E.pending=nil;E.blocked=false;E.status=E.enabled and "Open money exchanger" or "Disabled"
            end})
        card:Dropdown({Title="Sell rarities",Multi=true,Values=tiers,Default=tiers,Flag="CriminalSellRarities",Callback=function(v)
            local chosen=selectedMap(v,tierIndex);if chosen then E.selected=chosen end
        end})
        card:Dropdown({Title="Ignore item types",Multi=true,Values=ignores,Default=ignores,Flag="CriminalSellIgnore",Callback=function(v)
            local chosen=selectedMap(v,ignoreIndex);if chosen then E.ignored=chosen end
        end})
        local remote,loot,listener
        task.spawn(function()
            local ok,err=pcall(function()
                local folder=game:GetService("ReplicatedStorage"):WaitForChild("RobRushCharacter",15)
                assert(folder,"RobRushCharacter unavailable")
                local event=folder:WaitForChild("Inventory",15);local source=folder:WaitForChild("Loot",15)
                assert(event and source,"Inventory or Loot unavailable")
                local data=require(source)
                assert(type(data)=="table" and type(data.decode)=="function" and type(data.ITEMS)=="table","Loot data unavailable")
                if not E.alive then return end
                remote=event;loot=data
                listener=event.OnClientEvent:Connect(function(kind,node)
                    if kind=="fence" and typeof(node)=="Instance" then
                        E.node=node;E.openAt=os.clock();E.pending=nil;E.blocked=false;E.status="Exchanger opened"
                    elseif kind=="container" or kind=="trader" then
                        E.node=nil;E.pending=nil;E.blocked=false
                    end
                end)
            end)
            if not ok and E.alive then E.status="Unavailable: "..tostring(err) end
        end)
        local elapsed=0
        local heartbeat=RunService.Heartbeat:Connect(function(dt)
            elapsed=elapsed+dt;if elapsed<.3 then return end;elapsed=0
            if E.enabled and E.node and remote and loot then
                local gui=me:FindFirstChildOfClass("PlayerGui")
                gui=gui and gui:FindFirstChild("RRInventory")
                local open=gui and gui.Enabled and gui:GetAttribute("FenceOpen")==true
                if not E.node.Parent or (not open and os.clock()-E.openAt>1) then
                    E.node=nil;E.pending=nil;E.blocked=false;E.status="Open money exchanger"
                elseif open then
                    local ch=me.Character;local root=ch and ch:FindFirstChild("HumanoidRootPart");local hum=ch and ch:FindFirstChildOfClass("Humanoid")
                    local nearby=root and E.node:IsA("BasePart") and (root.Position-E.node.Position).Magnitude<=12+E.node.Size.Magnitude/2
                    if not nearby or not hum or hum.Health<=0 or ch:GetAttribute("RRState")~=nil then
                        E.node=nil;E.pending=nil;E.status="Exchanger out of range"
                    elseif not E.blocked then
                        local encoded=me:GetAttribute("RRInv")
                        if E.pending then
                            if encoded~=E.pending.encoded then E.pending=nil;E.status="Sale confirmed"
                            elseif os.clock()-E.pending.time>4 then E.pending=nil;E.blocked=true;E.status="No sale confirmation; reopen exchanger" end
                        end
                        if not E.pending and not E.blocked and type(encoded)=="string" then
                            local ok,cells=pcall(loot.decode,encoded)
                            if not ok or type(cells)~="table" then E.blocked=true;E.status="Could not read bag"
                            else
                                local indexes={}
                                local maxBatch=7*(tonumber(loot.COLUMNS) or 6)
                                local count=tonumber(me:GetAttribute("RRSlots")) or tonumber(loot.SLOTS) or 30
                                for slot=1,count do
                                    local id=cells[slot];local item=id and loot.ITEMS[id]
                                    if id~="cash_1" and type(item)=="table" then
                                        local kind=category[item.type] or (item.group=="gear" and "Other Gear" or nil)
                                        if E.selected[item.rarity] and not (kind and E.ignored[kind]) and canSellCamera(id,item) then
                                            indexes[#indexes+1]=slot
                                            if #indexes>=maxBatch then break end
                                        end
                                    end
                                end
                                if #indexes>0 then
                                    E.pending={encoded=encoded,time=os.clock()};E.status="Selling "..#indexes.." item(s)"
                                    local sent=pcall(function() remote:FireServer("sell",E.node,indexes) end)
                                    if not sent then E.pending=nil;E.blocked=true;E.status="Sale request failed" end
                                else E.status="No matching items" end
                            end
                        end
                    end
                end
            end
            update(status,E.enabled and E.status or "Disabled")
        end)
        local previousCleanup=playerCleanup
        playerCleanup=function() E.alive=false;E.enabled=false;heartbeat:Disconnect();if listener then listener:Disconnect() end;E.node=nil;previousCleanup() end
    end
    local Weapons=PlayerTab:SubTab({Title="Weapons",Icon="target"})
    local weaponWatch=Weapons:Section({Title="Weapon Status",Side="Left",Icon="activity"})
    local equippedLabel=weaponWatch:Label({Text="Equipped",Value="Waiting"})
    local magazineLabel=weaponWatch:Label({Text="Magazines",Value="Unavailable"})
    local weaponStatus=weaponWatch:Label({Text="Weapon adapter",Value="Disabled"})
    local W={recoil=false,spread=false,recoilPercent=0,spreadPercent=0,alive=true}
    local adapter,oldRecoil,recoilWrapper,originalSpread,lastSpread
    local installing=false
    local nextAttempt=0
    local adapterMessage="Disabled"
    local function stopWeaponAdapter()
        if not adapter then return end
        local ok,current=pcall(function() return adapter.recoilStep end)
        if ok and current==recoilWrapper then
            local restored=pcall(function() adapter.recoilStep=oldRecoil end)
            if not restored then adapterMessage="Recoil restore failed";return false end
        end
        if lastSpread~=nil then
            local restored=pcall(function()
                if adapter.SPREAD_EASE==lastSpread then adapter.SPREAD_EASE=originalSpread end
            end)
            if not restored then adapterMessage="Spread restore failed";return false end
        end
        adapter,oldRecoil,recoilWrapper,originalSpread,lastSpread=nil,nil,nil,nil,nil
        adapterMessage="Disabled"
        nextAttempt=0
        return true
    end
    local function loadWeaponAdapter()
        if adapter or installing or os.clock()<nextAttempt then return end
        installing=true;nextAttempt=os.clock()+3;adapterMessage="Loading"
        task.spawn(function()
            local ok,module=pcall(function()
                local folder=game:GetService("ReplicatedStorage"):FindFirstChild("RobRushWeapons")
                local source=folder and folder:FindFirstChild("GunFeel")
                assert(source and source:IsA("ModuleScript"),"GunFeel unavailable")
                return require(source)
            end)
            installing=false
            if not W.alive or not (W.recoil or W.spread) then return end
            if not ok or type(module)~="table" or type(module.recoilStep)~="function" or type(module.SPREAD_EASE)~="number" then
                adapterMessage="GunFeel unavailable";return
            end
            local previous=module.recoilStep
            local wrapper=function(...)
                local result=previous(...)
                if W.alive and W.recoil and typeof(result)=="Vector2" then return result*(W.recoilPercent/100) end
                return result
            end
            local success=pcall(function() module.recoilStep=wrapper end)
            if not success or module.recoilStep~=wrapper then adapterMessage="Module is read-only";return end
            adapter=module;oldRecoil=previous;recoilWrapper=wrapper;originalSpread=module.SPREAD_EASE;lastSpread=nil
            adapterMessage="Ready"
        end)
    end
    local recoil=Weapons:Module({Title="Recoil Control",Side="Left",Flag="WeaponRecoil",Default=false,
        Description="Scales the camera recoil returned by GunFeel.",Callback=function(v) W.recoil=v==true end})
    recoil:Slider({Title="Recoil remaining",Min=0,Max=100,Step=5,Default=0,Suffix="%",Flag="WeaponRecoilPercent",Callback=function(v) W.recoilPercent=clamp(v,W.recoilPercent,0,100) end})
    local spread=Weapons:Module({Title="Spread Control",Side="Right",Flag="WeaponSpread",Default=false,
        Description="Adjusts GunFeel's client spread multiplier.",Callback=function(v) W.spread=v==true end})
    spread:Slider({Title="Spread remaining",Min=0,Max=100,Step=5,Default=0,Suffix="%",Flag="WeaponSpreadPercent",Callback=function(v) W.spreadPercent=clamp(v,W.spreadPercent,0,100) end})
    local weaponElapsed=0
    local weaponConnection=RunService.Heartbeat:Connect(function(dt)
        if not W.alive then return end
        if W.recoil or W.spread then
            if not adapter then loadWeaponAdapter() else
                local ok,err=pcall(function()
                    if adapter.recoilStep~=recoilWrapper then adapterMessage="Recoil adapter replaced" end
                    local current=adapter.SPREAD_EASE
                    if W.spread then
                        if lastSpread~=nil and current~=lastSpread then originalSpread=current end
                        local value=originalSpread*(W.spreadPercent/100)
                        if current~=value then adapter.SPREAD_EASE=value end
                        lastSpread=value
                    elseif lastSpread~=nil then
                        if current==lastSpread then adapter.SPREAD_EASE=originalSpread end
                        lastSpread=nil
                    end
                end)
                if not ok then adapterMessage="Update failed: "..tostring(err) end
            end
        elseif adapter then stopWeaponAdapter() end
        weaponElapsed=weaponElapsed+dt
        if weaponElapsed<.25 then return end
        weaponElapsed=0
        local character=me.Character
        local weapon=character and character:GetAttribute("Weapon")
        update(equippedLabel,type(weapon)=="string" and weapon or "Unavailable")
        local a,b=me:GetAttribute("RRMag_0"),me:GetAttribute("RRMag_1")
        update(magazineLabel,(a~=nil or b~=nil) and ("Slot 1: "..tostring(a or "?").." | Slot 2: "..tostring(b or "?")) or "Unavailable")
        update(weaponStatus,adapterMessage)
    end)
    local previousPlayerCleanup=playerCleanup
    playerCleanup=function()
        W.alive=false
        weaponConnection:Disconnect()
        stopWeaponAdapter()
        previousPlayerCleanup()
    end
    local X={enabled=false,size=8,gap=4,thickness=2,dot=true,color=Color3.new(1,1,1)}
    local cross=Weapons:Module({Title="Custom Crosshair",Side="Right",Flag="WeaponCrosshair",Default=false,Callback=function(v) X.enabled=v==true end})
    cross:Slider({Title="Size",Min=2,Max=40,Default=8,Flag="WeaponCrossSize",Callback=function(v) X.size=clamp(v,X.size,2,40) end})
    cross:Slider({Title="Gap",Min=0,Max=30,Default=4,Flag="WeaponCrossGap",Callback=function(v) X.gap=clamp(v,X.gap,0,30) end})
    cross:Slider({Title="Thickness",Min=1,Max=6,Default=2,Flag="WeaponCrossThickness",Callback=function(v) X.thickness=clamp(v,X.thickness,1,6) end})
    cross:Toggle({Title="Center dot",Default=true,Flag="WeaponCrossDot",Callback=function(v) X.dot=v==true end})
    cross:ColorPicker({Title="Color",Default=X.color,Flag="WeaponCrossColor",Callback=function(v) if typeof(v)=="Color3" then X.color=v end end})
    local crossGui=Instance.new("ScreenGui");crossGui.Name="HollowMoonCrosshair";crossGui.IgnoreGuiInset=true;crossGui.ResetOnSpawn=false;crossGui.Parent=me:WaitForChild("PlayerGui")
    local pieces={}
    for i=1,5 do local f=Instance.new("Frame");f.AnchorPoint=Vector2.new(.5,.5);f.BorderSizePixel=0;f.Parent=crossGui;pieces[i]=f end
    local crossConnection=RunService.RenderStepped:Connect(function()
        local positions={{-X.gap-X.size/2,0},{X.gap+X.size/2,0},{0,-X.gap-X.size/2},{0,X.gap+X.size/2},{0,0}}
        for i,f in ipairs(pieces) do
            local p=positions[i];f.Position=UDim2.new(.5,p[1],.5,p[2]);f.Size=UDim2.fromOffset(i<=2 and X.size or X.thickness,(i==3 or i==4) and X.size or X.thickness);f.BackgroundColor3=X.color;f.Visible=X.enabled and (i~=5 or X.dot)
        end
    end)
    local stats=Weapons:Section({Title="Weapon Stats",Side="Right",Icon="activity"})
    local statsLabel=stats:Label({Text="Configuration",Value="Loading"})
    local weaponConfig
    task.spawn(function()
        local ok,result=pcall(function() local folder=game:GetService("ReplicatedStorage"):FindFirstChild("RobRushWeapons");local mod=folder and folder:FindFirstChild("Config");assert(mod and mod:IsA("ModuleScript"));return require(mod) end)
        if ok and type(result)=="table" and W.alive then weaponConfig=result end
    end)
    local statsElapsed=0
    local statsConnection=RunService.Heartbeat:Connect(function(dt)
        statsElapsed=statsElapsed+dt;if statsElapsed<.5 then return end;statsElapsed=0
        local ch=me.Character;local weapon=ch and ch:GetAttribute("Weapon");local cfg=weaponConfig and weaponConfig[weapon or ""]
        if type(cfg)~="table" then update(statsLabel,"Unavailable");return end
        local values={}
        for _,field in ipairs({"damage","range","mag","capacity","fireRate","reloadTime"}) do local value=cfg[field];if type(value)=="number" then values[#values+1]=field..": "..tostring(value) end end
        update(statsLabel,#values>0 and table.concat(values," | ") or "No numeric fields available")
    end)
    local weaponsCleanup=playerCleanup
    playerCleanup=function() crossConnection:Disconnect();statsConnection:Disconnect();crossGui:Destroy();weaponsCleanup() end
end

-- Re-initialize after Roblox teleports when the executor supports queuing.
local autoExecuteCleanup
do
    local url="https://raw.githubusercontent.com/Lolnoah101/testing1/refs/heads/main/README.md"
    local expectedMajor,expectedMinor,expectedPatch=1,9,7
    local inherited=env.HollowMoonHub_AutoExecuteTeleport==true
    env.HollowMoonHub_AutoExecuteTeleport=nil
    local A={alive=true,enabled=inherited,checking=false,ready=false,queued=false,status="Disabled",generation=0}
    local status
    local function display(message)
        A.status=message
        if status then update(status,message) end
    end
    local function queueFunction()
        if type(queue_on_teleport)=="function" then return queue_on_teleport end
        if type(queueonteleport)=="function" then return queueonteleport end
        if type(syn)=="table" and type(syn.queue_on_teleport)=="function" then return syn.queue_on_teleport end
        return nil
    end
    local function validate(source)
        if type(source)~="string" or source:sub(1,28)~="-- HollowMoonHub | Combat | " then return false,"Source is not HollowMoonHub" end
        local a,b,c=source:match('local VERSION = "(%d+)%.(%d+)%.(%d+)"')
        a,b,c=tonumber(a),tonumber(b),tonumber(c)
        if not a or a<expectedMajor or (a==expectedMajor and b<expectedMinor) or (a==expectedMajor and b==expectedMinor and c<expectedPatch) then
            return false,"GitHub source is older than v1.9.7"
        end
        local fn,err=loadstring(source)
        if type(fn)~="function" then return false,"Source did not compile: "..tostring(err) end
        return true
    end
    local function check()
        if not A.alive or not A.enabled or A.checking then return end
        A.generation=A.generation+1
        local generation=A.generation
        A.ready=false;A.checking=true
        if not queueFunction() then A.checking=false;display("Executor teleport queue unavailable");return end
        display("Checking GitHub source")
        task.spawn(function()
            local ok,source=pcall(function() return game:HttpGet(url) end)
            if not A.alive or not A.enabled or generation~=A.generation then return end
            A.checking=false
            if not ok then display("GitHub source unavailable");return end
            local good,reason=validate(source)
            if not good then display(reason);return end
            A.ready=true;display("Ready for teleport")
        end)
    end
    local section=Window.SettingsTab:Section({Title="Auto Execute",Side="Left",Icon="play"})
    status=section:Label({Text="Status",Value=inherited and "Checking" or "Disabled"})
    section:Toggle({Title="Auto Execute after teleport",Flag="AutoExecuteAfterTeleport",Default=inherited,
        Description="Reloads the current GitHub script after a game teleport.",Callback=function(v)
            A.enabled=v==true;A.generation=A.generation+1;A.checking=false;A.ready=false;A.queued=false
            if A.enabled then check() else display("Disabled") end
        end})
    section:Button({Title="Check source",Callback=function() if A.enabled then A.checking=false;check() else display("Enable Auto Execute first") end end})
    local queuedSource=([=[
local env = type(getgenv)=="function" and getgenv() or shared
local ok,source=pcall(function() return game:HttpGet(%q) end)
if not ok or type(source)~="string" or source:sub(1,28)~="-- HollowMoonHub | Combat | " then warn("[HollowMoonHub] Auto Execute source unavailable"); return end
local a,b,c=source:match('local VERSION = "(%%d+)%%.(%%d+)%%.(%%d+)"')
a,b,c=tonumber(a),tonumber(b),tonumber(c)
if not a or a<1 or (a==1 and b<9) or (a==1 and b==9 and c<7) then warn("[HollowMoonHub] Auto Execute source is outdated"); return end
local fn,err=loadstring(source)
if type(fn)~="function" then warn("[HollowMoonHub] Auto Execute compile failed: "..tostring(err)); return end
env.HollowMoonHub_AutoExecuteTeleport=true
local ran,reason=pcall(fn)
if not ran then env.HollowMoonHub_AutoExecuteTeleport=nil;warn("[HollowMoonHub] Auto Execute failed: "..tostring(reason)) end
]=]):format(url)
    local teleport=me.OnTeleport:Connect(function(state)
        if state~=Enum.TeleportState.Started or not A.enabled or A.queued then return end
        local queue=queueFunction()
        if not A.ready or not queue then display("Not queued: check source and executor");return end
        local ok,result=pcall(queue,queuedSource)
        if ok and result~=false then A.queued=true;display("Queued for teleport") else display("Queue failed: "..tostring(result)) end
    end)
    local failed=game:GetService("TeleportService").TeleportInitFailed:Connect(function(player)
        if player==me then A.queued=false;if A.enabled then display(A.ready and "Ready for teleport" or "Check source") end end
    end)
    autoExecuteCleanup=function() A.alive=false;A.enabled=false;A.generation=A.generation+1;teleport:Disconnect();failed:Disconnect() end
    if inherited and not A.checking and not A.ready then check() end
end

local function cleanup()
    if not S.alive then return end
    if autoExecuteCleanup then autoExecuteCleanup() end
    if playerCleanup then playerCleanup() end
    if visualCleanup then visualCleanup() end
    S.alive=false;uninstallSilent();connection:Disconnect();focusLost:Disconnect();focusGained:Disconnect();removing:Disconnect();RunService:UnbindFromRenderStep(renderName);gui:Destroy()
    if env[SESSION]==cleanup then env[SESSION]=nil end
end
env[SESSION]=cleanup
OasisUI:OnUnload(cleanup)

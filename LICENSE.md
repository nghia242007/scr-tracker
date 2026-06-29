local ReplicatedStorage = game:GetService("ReplicatedStorage")
local HttpService = game:GetService("HttpService")

-- Cấu hình ID vật phẩm
local targetIds = {
    [1162] = "Mega Gem Safe (Mythical)",
    [681] = "Gem Safe (Legendary)"
}

-- KHAI BÁO BIẾN Ở NGOÀI ĐỂ CẢ 2 LUỒNG CÙNG DÙNG ĐƯỢC
local inventoryCounts = {
    [1162] = 0,
    [681] = 0
}

-- LUỒNG CHÍNH: QUÉT DỮ LIỆU
task.spawn(function()
    while true do
        print("⏳ ĐANG TRÍCH XUẤT DATA KHO ĐỒ...")
        
        -- Reset lại đếm trước khi quét mỗi vòng
        inventoryCounts[1162] = 0
        inventoryCounts[681] = 0

        local success, rawData = pcall(function()
            return ReplicatedStorage:WaitForChild("Events"):WaitForChild("Data"):WaitForChild("GetAll"):InvokeServer()
        end)

        if success and type(rawData) == "table" then
            local inventoryData = rawData.Inventory or rawData.Items or rawData.SaveVars or rawData
            
            local function parseSlot(slotData)
                if type(slotData) == "table" then
                    local itemId = tonumber(slotData.Id or slotData.ItemId or slotData.Item or slotData[1])
                    if itemId and targetIds[itemId] then
                        local amount = tonumber(slotData.Amount or slotData.Quantity or slotData.Count or slotData[2]) or 1
                        inventoryCounts[itemId] = inventoryCounts[itemId] + amount
                    end
                end
            end

            for _, v in pairs(inventoryData) do
                if type(v) == "table" then
                    parseSlot(v)
                    for _, subV in pairs(v) do
                        parseSlot(subV)
                    end
                end
            end
        end
        task.wait(20)
    end
end)
-- LUỒNG PHỤ: GỬI WEB
task.spawn(function()
    -- CẬP NHẬT ĐÚNG ĐƯỜNG DẪN /api/update
    local SERVER_URL = "https://wanted-scrooge-embargo.ngrok-free.dev/api/update"

    local request_func = request or http_request or (http and http.request) or (syn and syn.request)
    while true do
        if request_func then
            local payload = {
                username = game:GetService("Players").LocalPlayer.Name,
                gs = inventoryCounts[681] or 0,
                mgs = inventoryCounts[1162] or 0
            }
            
            local success, response = pcall(function()
                return request_func({
                    Url = SERVER_URL,
                    Method = "POST",
                    Headers = {["Content-Type"] = "application/json"},
                    Body = HttpService:JSONEncode(payload)
                })
            end)
            
            -- Kiểm tra nếu thành công
            if success and response and response.StatusCode == 200 then
                print("✅ [WebSync] Đã gửi dữ liệu thành công!")
            else
                warn("❌ [WebSync] Lỗi: " .. (response and response.StatusCode or "Unknown"))
            end
        end
        task.wait(20)
    end
end)

--mod-version:3

-- DESCRIPTION: Integrated keyboard driven directory editor and project manager
-- NAME       : Direz
-- AUTHOR     : Eritze
-----------------------------------------------------------------------
-- GOALS      : to provide a easy to install one file plugin for better workflows in the lite xl editor
-----------------------------------------------------------------------

local core = require "core"
local common = require "core.common"
local style = require "core.style"
local view = require "core.view"
local command = require "core.command"
local keymap = require "core.keymap"
local cmdview = require "core.commandview"
local docview = require "core.docview"
local rootview = require "core.rootview"
local statusview = require "core.statusview"
local dirwatch = require "core.dirwatch"
local config = require "core.config"
local document = require "core.doc" 
local syntax = require "core.syntax" 

local color_sets = {
    
    {
         dir_list_color = style.syntax["function"],
         dir_type_color = style.syntax["normal"],
         file_type_color = style.syntax["symbol"], 
         special_type_color = style.syntax["keyword2"] ,
         special2_type_color = style.syntax["keyword"],
         selector_color = style.selection,
         bg_color = style.background,
         bg_sep_color = style.background,
         mark_color = style.syntax["comment"],
         filtered_color = style.dim,
         cc_text_color = style.syntax["symbol"],
         cc_error_color = style.error,
         cc_warning_color = style.warning,
         cc_bg_color = style.dim, 
         cc_number_color = style.syntax["function"],
         cc_path_color = style.syntax["keyword"],
         cc_success_color = { common.color "#5D9962" },
         cc_special_color = { common.color "#AB65AA"},
    },
    {
         dir_list_color = { common.color "#6B736B" },
         dir_type_color = style.syntax["symbol"],
         file_type_color = style.syntax["symbol"], 
         special_type_color = { common.color "#999DD0" },
         special2_type_color = style.syntax["symbol"],
         selector_color = style.selection,
         bg_color = style.background,
         bg_sep_color = { common.color "#191919" },
         mark_color = { common.color "#4F1616"},
         filtered_color = style.dim,
         cc_text_color = {common.color "#FFFFFF"},
         cc_error_color = { common.color "#FF0000"},
         cc_warning_color = {common.color "#FFFF00"},
         cc_bg_color = {common.color "#171717"}, 
         cc_number_color = {common.color "#FFFFD6"},
         cc_path_color = { common.color "#73BFBA" },
         cc_success_color = { common.color "#5D9962" },
         cc_special_color = { common.color "#AB65AA"},
    },
}

config.plugins.direz = common.merge({
  -- Default direz config
  dirview_proportional_default_size = 0.6,
  dirview_scale_incriment = 0.25,
  cursor_move_magnitude = 8,
  color_set = 2,
  dirview_content_scale = 0.95,
  compile_command_shell =  {}
  
}, config.plugins.direz)

-- COLORS

local dir_list_color = color_sets[config.plugins.direz.color_set].dir_list_color  
local dir_type_color = color_sets[config.plugins.direz.color_set].dir_type_color  
local file_type_color = color_sets[config.plugins.direz.color_set].file_type_color  
local special_type_color = color_sets[config.plugins.direz.color_set].special_type_color
local special2_type_color = color_sets[config.plugins.direz.color_set].special2_type_color
local selector_color = color_sets[config.plugins.direz.color_set].selector_color
local bg_color = color_sets[config.plugins.direz.color_set].bg_color
local bg_sep_color = color_sets[config.plugins.direz.color_set].bg_sep_color
local mark_color = color_sets[config.plugins.direz.color_set].mark_color
local filtered_color = color_sets[config.plugins.direz.color_set].filtered_color

-- compile commands colors

-- DJ cp stands for DJ cupcake party 

local cc_error_color = color_sets[config.plugins.direz.color_set].cc_error_color  
local cc_warning_color = color_sets[config.plugins.direz.color_set].cc_warning_color  
local cc_bg_color = color_sets[config.plugins.direz.color_set].cc_bg_color  
local cc_number_color = color_sets[config.plugins.direz.color_set].cc_number_color  
local cc_path_color = color_sets[config.plugins.direz.color_set].cc_path_color
local cc_text_color = color_sets[config.plugins.direz.color_set].cc_text_color
local cc_success_color = color_sets[config.plugins.direz.color_set].cc_success_color
local cc_special_color = color_sets[config.plugins.direz.color_set].cc_special_color

local FONT = style.font
local dirview_dest_size = 0 

local dirview_proportional_default_size = config.plugins.direz.dirview_proportional_default_size
local dirview_proportional_current_size = dirview_proportional_default_size

local dirview_init_size = true
local dirview_default_size = 0

local dirview_scale_incriment = config.plugins.direz.dirview_scale_incriment
local last_active_file = nil
local current_selected_file = 2
local current_scroll_y = 0
local current_scroll_x = 0
local current_instant_scroll_y = 0
local cursor_move_magnitude = config.plugins.direz.cursor_move_magnitude
local dirview_visible = true

local Linux = "Linux" 
local Windows = "Windows"

-- internal data
local global_match_string = ""
local marked_files = {}
local current_path = core.project_dir
local previous_path = core.project_dir
local current_path_files = { }
local current_path_file_name_array = {}
local current_path_file_hash_map = {}

local dirview_content_scale_incriment = 0.1
local dirview_content_scale = config.plugins.direz.dirview_content_scale
local dirview_content_padding_scale = config.plugins.direz.dirview_content_scale
local padding = 16

local font_scale = common.round(20 * dirview_content_scale)
--FONT:set_size(font_scale)

local font_height = FONT:get_height()

-- Direz variables end 
-- projects variables begin

local project_mode_active = false 
local structure_of_projects = 
{
  ["RECENTS"] = {
    
  },
  ["TOTALS"] = {
  
  },
  ["PIEXISTS@"] = {
    
  },
}

local last_path_before_active_project = core.project_dir

local currently_active_project = {
    active = false,
    name = "",
    current_active_files = {},
    path = "", 
}

-- COMPILE COMMAND  -- section -- this is not supposed to replace a real terminal this is mostly designed around copiling code but it can work as a sort of terminal in need

local text_buffer = document:extend() -- read_only_buffer
function text_buffer:__tostring() return "text_buffer" end

local text_buffer_view = docview:extend() -- custom user read only buffer class 
function text_buffer_view:__tostring() return "text_buffer_view" end
text_buffer_view.context = "application"

local compile_command_last_command_stack = {}
local compile_command_last_command = ""
local compile_command_process_active = false
local compile_command_shell = config.plugins.direz.compile_command_shell
local compile_command_current_view = false
local compile_commandview_dest_size = 0
local compile_commandview_proportional_default_size = config.plugins.direz.dirview_proportional_default_size
local compile_commandview_proportional_current_size = compile_commandview_proportional_default_size
-- 

-- init methods
local windows_process_handle  = nil
if PLATFORM == Windows then -- starts a powershell process once on windows for the directory view --
    windows_process_handle = process.start({"powershell","-NoProfile","-NoLogo", "-NonInteractive","-NoExit", },{cwd = current_path ,stdout = process.REDIRECT_PIPE, stdin= process.REDIRECT_PIPE , stderr = process.REDIRECT_STDOUT  }) 
end

-- if not windows prob some unix like os  so using bash is a safe bet 
if #compile_command_shell <= 0 then
    if PLATFORM == Windows then
        compile_command_shell = {"cmd","/D","/K","prompt $g"}
    else
        compile_command_shell = {"bash"}
    end
end

local compile_command_shell_process = nil
 -- another process on windows , to bad for windows users , the two processes cant be mixing for stability , must suck being a windows user 
-- bonus my plugin uses twice as much ram as lite xl itself on winodws by vs code standars its still prob super low still lol 
local function start_compile_command_shell_process()
    compile_command_shell_process = process.start(compile_command_shell,{cwd = current_path ,stdout = process.REDIRECT_PIPE, stdin= process.REDIRECT_PIPE , stderr = process.REDIRECT_STDOUT  }) 
end
start_compile_command_shell_process()

local function strip_trailing_pathsep(file_name) 
    local processed_name  = file_name:gsub("[/\\]+$","")
    return processed_name
end

local function strip_spaces_from_both_sides(text) 
    local processed_text = string.gsub(text ,"^%s+","")
    return string.gsub(processed_text ,"%s+$","")
end

local function size_conversion(bytes) -- helper size conv func
    local converted_string = ""
    if bytes >= 1073741824 then 
            bytes = (bytes / 1073741824)
            converted_string = string.format("%.2f",bytes).." GiB "
        elseif bytes >= 1048576 then 
            bytes = (bytes / 1048576)
            converted_string = string.format("%.2f",bytes).." MiB "
        elseif bytes  >= 1024 then           
            bytes = (bytes / 1024)
            converted_string = string.format("%.2f",bytes).." KiB "
        else
            converted_string = bytes.."  b  "
    end

    return converted_string
end

local function windows_directory_parse () -- complicated windows parse because io.popen didnt work at all , but thsi works very well now
    
    local EOF_code = "ELx67^~"                                
    local SOF_code = "SLxl67^~"
--  local command_to_write = "echo "..SOF_code.."\r\n ls -Force "..'"'.. current_path ..'"'.."\r\n".."echo "..EOF_code.."\r\n" -- OLD SLOW 
    local command_to_write = "echo "..SOF_code.."\r\n ls -Force "..'"'.. current_path ..'"'..' | ForEach-Object {"$($_.Mode)`t  $($_.LastWriteTime.ToString('.."'yyyy-MM-dd   HH:mm'"..'))`t$($_.Length)`t$($_.Name)" }'.."\r\n".."echo "..EOF_code.."\r\n" 
    
    local written , errmsg , errcode = windows_process_handle:write(command_to_write)

    if written ==  nil then
        core.log(" write error " .. written.." "..errmsg.." "..errcode )
        return
    end

    local read_began = false
    local data_buff = ""
    
    while true  do
        local data , err =  windows_process_handle:read_stdout(4096)
        
        if data and #data > 0  then
        
            if  not read_began  then
                if string.find(data_buff..data, SOF_code,1,true) ~= nil then
                    read_began = true
                    data_buff =  data_buff .. data
                end
            else
                if string.find(data_buff..data, EOF_code,1,true) ~= nil then
                        
                    data_buff = data_buff..data
                    
                    break
                else
                    data_buff = data_buff..data
                end
            end     
        elseif err  then
            core.log("err "..err)
            break
        else
            windows_process_handle:wait()
        end
        
    end

--   core.log(data_buff)
    
    local temp_path_file_names = system.list_dir(current_path)
    current_path_files[#current_path_files+1] = {type_info = "total( "..#temp_path_file_names.." )", name = "", type = "" ,color = special2_type_color,  type_color = file_type_color}
    
    for line in data_buff:gmatch("[^\n]+") do 
        local file_type_data = {type_info = "", name = "", type = "" ,color = 0 , type_color = 0}
        if  string.match(line,"^[- d]") ~= nil then
                if string.match(line,"^[d]") ~= nil then
                    file_type_data.type = "dir"
                    file_type_data.type_color = special_type_color
                else
                    file_type_data.type = "file"
                    file_type_data.type_color = file_type_color 
                end
                file_type_data.color = file_type_color
                local ls_footer_start, ls_footer_end  = line:find("%d+[:]%d+")

                if ls_footer_start == nil or ls_footer_end == nil  then
                    break
                end
                file_type_data.name = "" 
                local ls_footer = string.sub(line,1,ls_footer_end)
                local for_processing_f_info  =  string.sub(line,ls_footer_end+1, #line)
                local size_data = ""
                local size_data_process = string.gsub(for_processing_f_info,"^%s+","")
                size_data = string.match( size_data_process  , "^%d+" )    
                
                local f_name_start, f_name_end  = string.find(for_processing_f_info,size_data,1,true)
                file_type_data.name = string.gsub(string.sub(for_processing_f_info,f_name_end+1,#for_processing_f_info) ,"^%s+","")    
                
                size_data = size_conversion( tonumber( size_data ) )
                file_type_data.name = string.gsub(file_type_data.name,"%s+$","")
                
                file_type_data.type_info = ls_footer .. "    " .. size_data
                
                current_path_file_name_array[#current_path_file_name_array+1] = file_type_data.name
                
                current_path_file_hash_map[file_type_data.name] = #current_path_files+1
                
                if file_type_data.type == "dir" then
                    file_type_data.name = file_type_data.name .. PATHSEP
                end 
                current_path_files[#current_path_files+1] = file_type_data
                
        end 
    end
end

local function unix_directory_parse() -- ls command parse
    local temp_path_file_names = system.list_dir(current_path)
    local cmd_arg = "ls ".."'"..current_path.."'".." -lah --color=never --time-style=+%Y-%m-%d_%H:%M:%S "
--    core.log(cmd_arg)
    local shell_handle = io.popen(cmd_arg)
    local i = 1 

    for line in shell_handle:lines() do 
        
        if i ~= 2 and i ~= 3 then
            local file_type_data = {type_info = "", name = "", type = "" ,color = 0 , type_color = 0}
            file_type_data.type_info = line
            
            if line:sub(1,1) == "d" then
                file_type_data.type = "dir"
            else
                file_type_data.type = "file"
            end
            
            if i == 1 then
                file_type_data.color = special2_type_color
                file_type_data.type_color = file_type_color
            else
                if file_type_data.type == "file" then
                    file_type_data.color = file_type_color
                    file_type_data.type_color = file_type_color
                else
                    file_type_data.color = file_type_color
                    file_type_data.type_color = special_type_color
                end
                
                local ls_footer_start, ls_footer_end  = line:find("%d+[:]%d+")
                local  ls_footer = line:sub(1,ls_footer_end)
                
                file_type_data.name =  string.gsub(line:sub(ls_footer_end+4,#line),"^%s+","")

                current_path_file_name_array[#current_path_file_name_array+1] = file_type_data.name
                current_path_file_hash_map[file_type_data.name] = #current_path_files+1
                
                if file_type_data.type == "dir" then
                    file_type_data.name = file_type_data.name .. PATHSEP
                end
                
                file_type_data.type_info = ls_footer
                
            end
            current_path_files[#current_path_files+1] = file_type_data
        end

        i = i + 1 

    end
    
    shell_handle:close()
    
end

local function default_directory_parse() -- fallback directory parse when the os is not windows or linux 

    local temp_path_file_names = system.list_dir(current_path)
    local file_type_data = {type_info = "", name = "", type = "" , type_color = 0}
    local file_info_table = {}
    local current_file = ""
    current_path_files[#current_path_files+1] = {type_info = "total( "..#temp_path_file_names.." )", name = "", type = "" ,color = special2_type_color,  type_color = file_type_color}
    for i=1 , #temp_path_file_names do 
        local file_info_table = {}
        local file_type_data = {type_info = "", name = "", type = "" ,color = 0 , type_color = 0}
        current_file = temp_path_file_names[i]
        file_info_table.name = current_file
        file_type_data.name = current_file
        
        local file_info = system.get_file_info(current_path..PATHSEP..current_file)
        
        current_path_file_hash_map[file_type_data.name] = #current_path_files+1
        current_path_file_name_array[#current_path_file_name_array+1] = file_type_data.name
        
        if file_info.type ~= "file" then 
            file_type_data.name = file_type_data.name..PATHSEP
        end

        file_info_table.size = size_conversion(file_info.size )
        
        file_info_table.type = file_info.type 
        file_type_data.type = file_info.type 
        
        if file_info.type == "file" then
            file_type_data.color = file_type_color
            file_type_data.type_color = file_type_color
            file_info_table.type = " -  "
        else
            file_type_data.color = file_type_color
            file_type_data.type_color = special_type_color
            file_info_table.type = " d  "
        end
        if  file_info.modified == false then
            file_info_table.modified = "o  "
        else 
            file_info_table.modified = "x  "
        end
        
        file_type_data.type_info = file_info_table.type.." "..file_info_table.modified.." "..file_info_table.size
        current_path_files[#current_path_files+1] = file_type_data
        
    end


end
-- compile command construction

function text_buffer:new()text_buffer.super.new(self)end
function text_buffer:undo()end -- not needed methods for safety they are overwritten 
function text_buffer:redo()end
function text_buffer:text_input(text, idx)end
function text_buffer:save()end
function text_buffer:delete_to_cursor(idx, ...)end
function text_buffer:reload()end
function text_buffer:set_filename(filename, abs_filename)end
function text_buffer:load(filename)end
function text_buffer:indent_text(unindent, line1, col1, line2, col2)end
function text_buffer:insert(line, col, text) end
function text_buffer:raw_insert(line, col, text, undo_stack, time) end
function text_buffer:remove(line1, col1, line2, col2) end
function text_buffer:raw_remove(line1, col1, line2, col2, undo_stack, time) end

local function sort_positions(line1, col1, line2, col2)
  if line1 > line2 or line1 == line2 and col1 > col2 then
    return line2, col2, line1, col1, true
  end
  return line1, col1, line2, col2, false
end
function text_buffer:clear_from_buffer(line1, col1, line2, col2 ) -- custom buffer io function 
  line1, col1 = self:sanitize_position(line1, col1)
  line2, col2 = self:sanitize_position(line2, col2)
  line1, col1, line2, col2 = sort_positions(line1, col1, line2, col2)
  local before = self.lines[line1]:sub(1, col1 - 1)
  local after = self.lines[line2]:sub(col2)
  local line_removal = line2 - line1
  local col_removal = col2 - col1
  common.splice(self.lines, line1, line_removal + 1, { before .. after })
  local merge = false
  for idx, cline1, ccol1, cline2, ccol2 in self:get_selections(true, true) do
    if cline2 < line1 then break end
    local l1, c1, l2, c2 = cline1, ccol1, cline2, ccol2

    if cline1 > line1 or (cline1 == line1 and ccol1 > col1) then
      if cline1 > line2 then
        l1 = l1 - line_removal
      else
        l1 = line1
        c1 = (cline1 == line2 and ccol1 > col2) and c1 - col_removal or col1
      end
    end
    if cline2 > line1 or (cline2 == line1 and ccol2 > col1) then
      if cline2 > line2 then
        l2 = l2 - line_removal
      else
        l2 = line1
        c2 = (cline2 == line2 and ccol2 > col2) and c2 - col_removal or col1
      end
    end
    if l1 == line1 and c1 == col1 then merge = true end
    self:set_selections(idx, l1, c1, l2, c2)
  end
  if merge then
    self:merge_cursors()
  end
  self.highlighter:remove_notify(line1, line_removal)
  self:sanitize_selection()
end

local function split_lines(text)
  local res = {}
  for line in (text .. "\n"):gmatch("(.-)\n") do
    table.insert(res, line)
  end
  return res
end
function text_buffer:write_to_buffer(line, col, text)
  local lines = split_lines(text)
  local len = #lines[#lines]
  local before = self.lines[line]:sub(1, col - 1)
  local after = self.lines[line]:sub(col)
  for i = 1, #lines - 1 do
    lines[i] = lines[i] .. "\n"
  end
  lines[1] = before .. lines[1]
  lines[#lines] = lines[#lines] .. after
  common.splice(self.lines, line, 1, lines)
  for idx, cline1, ccol1, cline2, ccol2 in self:get_selections(true, true) do
    if cline1 < line then break end
    local line_addition = (line < cline1 or col < ccol1) and #lines - 1 or 0
    local column_addition = line == cline1 and ccol1 > col and len or 0
    self:set_selections(idx, cline1 + line_addition, ccol1 + column_addition, cline2 + line_addition, ccol2 + column_addition)
  end
  self.highlighter:insert_notify(line, #lines - 1)
  self:sanitize_selection()
end

function text_buffer_view:new()
    text_buffer_view.super.new(self, text_buffer() )
    self.resizable = true
end
function text_buffer_view:get_gutter_width()
  local padding = style.padding.x * 2
  return padding/2, padding
end
function text_buffer_view:set_target_size()end
function text_buffer_view:draw_line_body(line, x, y)
  local lh = self:get_line_height()
  for lidx, line1, col1, line2, col2 in self.doc:get_selections(true) do
    if line >= line1 and line <= line2 then
      local text = self.doc.lines[line]
      if line1 ~= line then col1 = 1 end
      if line2 ~= line then col2 = #text + 1 end
      local x1 = x + self:get_col_x_offset(line, col1)
      local x2 = x + self:get_col_x_offset(line, col2)
      if x1 ~= x2 then
        renderer.draw_rect(x1, y, x2 - x1, lh, style.selection)
      end
    end
  end
  return self:draw_line_text(line, x, y)
end
function text_buffer_view:draw_seperator() -- to draw th eseperater on top of the current viewport
    renderer.draw_rect(self.position.x , self.position.y , self.size.x , 1 , style.text) 
end
function text_buffer_view:draw()
  self:draw_background(cc_bg_color)
  local minline, maxline = self:get_visible_line_range()
  local lh = self:get_line_height()
  local x, y = self:get_line_screen_position(minline)
  for i = minline, maxline do
    y = y + (self:draw_line_body(i, x, y) or lh)
  end
  self:draw_overlay()
  core.root_view:defer_draw(self.draw_seperator, self)
end

function text_buffer_view:update()
    text_buffer_view.super.update(self)
    self:move_towards(self.size, "y", compile_commandview_dest_size, 0.3,"text_buffer_view")
end

command.map["doc:save-as"].predicate = command.generate_predicate("core.docview!")
command.map["doc:save"].predicate = command.generate_predicate("core.docview!")
command.map["doc:go-to-line"].predicate = command.generate_predicate("core.docview!")
command.map["doc:create-cursor-previous-line"].predicate = command.generate_predicate("core.docview!")
command.map["doc:create-cursor-next-line"].predicate = command.generate_predicate("core.docview!")

-- initilization
local compile_command_view = text_buffer_view()
core.root_view:get_active_node():split("down", compile_command_view, {y = true}, { y = true })


local dir_watcher = dirwatch:new()

local dirview = view:extend()

function dirview:new()
    dirview.super.new(self)
    self.caption = "Direz"
    self.scrollable = true
end

local function is_current_view_owned_by_self() 
    if core.active_view:is(dirview) or core.active_view:is(text_buffer_view) then
            return true 
    else
            return false
    end
end

local function get_active_swap_view()
    if compile_command_current_view then
        return compile_command_view
    else 
        return dirview()
    end
end


function dirview:get_name()
    return "direz"
end

function dirview:get_scrollable_size()
    return ((padding/2)+font_height) * #current_path_files  
end

function dirview:get_h_scrollable_size()
    return core.root_view.size.x * ( 2000 / core.root_view.size.y )
end

function dirview:set_target_size()
    return self.size
end


function dirview:update() -- basic chaning of values
    if dirview_init_size then
        self.size.y = 0 
        dirview_init_size = false
    else
        self:move_towards(self.size, "y", dirview_dest_size, 0.3, "dirview")
    end

    if dirview_visible == false and self.size.y == 0 then return end

    
   current_instant_scroll_y = self.scroll.y 
   self.scroll.to.y = current_scroll_y
   self.scroll.to.x = current_scroll_x
   self:move_towards(self.scroll, "y", self.scroll.to.y, 0.3, "scroll")
   self:move_towards(self.scroll, "x", self.scroll.to.x, 0.3, "scroll")
       
end

local dirview_x = 0
local  dirview_y  = 0
local dirview_w  = 0
local  dirview_h = 0


function dirview:draw_seperator() -- to draw th eseperater on top of the current viewport
    renderer.draw_rect(self.position.x , self.position.y , dirview_w , 1 , style.text) 
end

function dirview:draw() -- the main cross platform  drawing function dynamically scales and positioned to the realatve window
    
    self:draw_background(style.background)

    if self.position.y <= 0 then return end

    local x_padding = padding * 2
    dirview_x, dirview_y  = self:get_content_offset()
    dirview_w, dirview_h = self.size.x , self.size.y

    renderer.draw_rect(dirview_x, dirview_y  ,FONT:get_width(current_path_files[2].type_info)+x_padding, self:get_scrollable_size()+dirview_h  , bg_sep_color)

    --renderer.draw_rect(dirview_x + x_padding, dirview_y  + padding, FONT:get_width(current_path), font_height, special_type_color)
    renderer.draw_text(FONT, current_path , dirview_x + x_padding , dirview_y  + padding , dir_list_color)
    
    for i=1 , #marked_files do 
        if current_path_file_hash_map[marked_files[i]] ~= nil then
            local mark_y_pos = (dirview_y  + padding +  (current_path_file_hash_map[marked_files[i]] * (font_height + padding /2 ) ))  - padding/4
            renderer.draw_rect(dirview_x, mark_y_pos , dirview_w , font_height+padding/2 , mark_color)
            
        end
        
    end
    
    renderer.draw_rect(dirview_x, (dirview_y  + padding +  (current_selected_file * (font_height + padding /2 ) ))  , dirview_w , font_height, selector_color)
    for i=1 , #current_path_files do 
        if not project_mode_active then
            if PLATFORM == Linux then
                
                local text_y = (dirview_y  + padding +  (i * (font_height + padding /2 ) ))  
                local text_x = dirview_x  + x_padding
                renderer.draw_text(FONT,current_path_files[i].type_info  , text_x, text_y, current_path_files[i].color)
                renderer.draw_text(FONT,current_path_files[i].name  , text_x + FONT:get_width(current_path_files[i].type_info) + padding , text_y, current_path_files[i].type_color )
    
            elseif PLATFORM == Windows  then 
    
                local text_y = (dirview_y  + padding +  (i * (font_height + padding /2 ) ))  
                local text_x = dirview_x  + x_padding
                renderer.draw_text(FONT,current_path_files[i].type_info  , text_x, text_y, current_path_files[i].color)
                renderer.draw_text(FONT,current_path_files[i].name  , text_x + 28*font_scale + padding , text_y, current_path_files[i].type_color )
    
            else
    
                local text_y = (dirview_y  + padding +  (i * (font_height + padding /2) ))  
                local text_x = dirview_x  + x_padding
                renderer.draw_text(FONT,current_path_files[i].type_info  , text_x, text_y, current_path_files[i].color)
                renderer.draw_text(FONT,current_path_files[i].name  , text_x + 11*font_scale + padding , text_y, current_path_files[i].type_color )
                
            end
        else
            local text_y = (dirview_y  + padding +  (i * (font_height + padding /2 ) ))  
            local text_x = dirview_x  + x_padding
            renderer.draw_text(FONT,current_path_files[i].type_info  , text_x, text_y, current_path_files[i].color)
            renderer.draw_text(FONT,current_path_files[i].name  , text_x + FONT:get_width(current_path_files[i].type_info) + padding , text_y, current_path_files[i].type_color )
        end
           
    end

    core.root_view:defer_draw(self.draw_seperator, self)
    
end

local function regex_filter(mode,text_input) -- sorting based on lua pattersn
   local qualified_entries = {} 
   local unqualified_entries = {}
   local header = current_path_files[1]
   local match_string = ""
   if mode ~= "file" and mode ~= "whole" then
        mode = "file"
   end
   for i = 2 , #current_path_files do
        if mode == "file" then
            match_string = current_path_files[i].name
        else
            match_string = current_path_files[i].type_info.." "..current_path_files[i].name
        end
        local sucess , result = pcall(string.find ,match_string ,text_input)
        if not sucess then
            return
        end
        if result ~= nil then
                qualified_entries[#qualified_entries+1] = current_path_files[i]
        else
                unqualified_entries[#unqualified_entries+1] = current_path_files[i]
        end
   end
   current_path_files = {}
   current_path_files[1] = header
   for i=1, #qualified_entries do
        if qualified_entries[i].type == "dir" then
            qualified_entries[i].color = file_type_color
            qualified_entries[i].type_color = special_type_color
        else
            qualified_entries[i].color = file_type_color
            qualified_entries[i].type_color = file_type_color
        end
        
        current_path_files[#current_path_files+1] = qualified_entries[i]
        if current_path_file_hash_map[ strip_trailing_pathsep(qualified_entries[i].name) ] ~= nil then
            current_path_file_hash_map[ strip_trailing_pathsep(qualified_entries[i].name) ] = #current_path_files
        end
        
   end
   
   for i=1, #unqualified_entries do
        unqualified_entries[i].color = filtered_color
        unqualified_entries[i].type_color = filtered_color
        current_path_files[#current_path_files+1] = unqualified_entries[i]
        if current_path_file_hash_map[ strip_trailing_pathsep(unqualified_entries[i].name) ] ~= nil then
            current_path_file_hash_map[ strip_trailing_pathsep(unqualified_entries[i].name) ] = #current_path_files
        end
   end
   
end

local function get_directory_files() -- main corss platform solution to parsing getting the data and utulizing and formating the final output directory data  structures
    current_path_files = {}
    current_path_file_name_array = {}
    current_path_file_hash_map = {}
    
    if PLATFORM == Linux then
        unix_directory_parse()  
    elseif PLATFORM == Windows then 
        windows_directory_parse()
    else
        default_directory_parse()
    end
    
    if #current_path_files <= 1 then
        current_path_files[#current_path_files+1] = {type_info = "There are no files in directory !  ", name = "", type = "NaN" ,color = file_type_color,  type_color = file_type_color}
    else
        if #global_match_string > 0 and #global_match_string ~= ""  then
            regex_filter("file",global_match_string)
        end
        for i = #marked_files , 1 , -1 do 
            if current_path_file_hash_map[marked_files[i]] == nil then
                table.remove(marked_files, i)
            end
        end
    end
       
end

local function update_dirwatcher_path() -- this is to change the currently watched directory
   dir_watcher:unwatch(previous_path) 
   dir_watcher:watch(current_path,true) 
end

local function scroll_horizontally(dir)
    if dir == "right"  then
        current_scroll_x = current_scroll_x + core.root_view.size.x/2
        if current_scroll_x > dirview:get_h_scrollable_size() then
            current_scroll_x = dirview:get_h_scrollable_size()
        end
    else
        current_scroll_x = current_scroll_x - core.root_view.size.x/2
        if current_scroll_x < 0 then
            current_scroll_x = 0
        end
    end
end

local function scroll(direction,magnitude)

    if direction == "up" then
         current_scroll_y = current_scroll_y -  magnitude
         if current_scroll_y < 0 then
            current_scroll_y = 0
         end
    else
         current_scroll_y = current_scroll_y +  magnitude
         if current_scroll_y > dirview:get_scrollable_size() then
            current_scroll_y = dirview:get_scrollable_size()
         end
    end

end

local function scroll_abs(value ) -- helper function to set the current viewport

     current_scroll_y = value

     if current_scroll_y < 0 then
            current_scroll_y = 0
    
    elseif current_scroll_y > dirview:get_scrollable_size() then
            current_scroll_y = dirview:get_scrollable_size()
    end

end

local function scroll_to_cursor_pos() -- scroling behaviour of the viewport
    current_scroll_y =   (   padding +  (current_selected_file * (font_height + padding /2 ) ))  - dirview_h/2.2

    if current_scroll_y < 0 then
            current_scroll_y = 0
    
    elseif current_scroll_y > dirview:get_scrollable_size() then
            current_scroll_y = dirview:get_scrollable_size()
    end
    
end

local function change_content_scale(modifier) -- this is to change the  
    local max_padding_scale = 1
    local min_padding_scale = 0.5
    local max_scale = 5
    local min_scale = 0.1
    if modifier == "increase" then
        dirview_content_scale = dirview_content_scale + dirview_content_scale_incriment 
        dirview_content_padding_scale = dirview_content_padding_scale + dirview_content_scale_incriment 
        if dirview_content_padding_scale > max_padding_scale then
            dirview_content_padding_scale = max_padding_scale
        end
        if dirview_content_scale > max_scale then
            dirview_content_scale = max_scale
        end
    else
        dirview_content_scale = dirview_content_scale - dirview_content_scale_incriment 
        dirview_content_padding_scale = dirview_content_padding_scale - dirview_content_scale_incriment 
        if dirview_content_padding_scale < min_padding_scale then
            dirview_content_padding_scale = min_padding_scale
        end
        if dirview_content_scale < min_scale then
            dirview_content_scale = min_scale
        end
        
    end
    padding = common.round(20 * dirview_content_padding_scale)
    font_scale = common.round(20 * dirview_content_scale)
    FONT:set_size(font_scale)
    font_height = FONT:get_height()
    scroll_to_cursor_pos()
    
end

local function mark_a_file() --  this is used for opperations where you need to act on multiple files at once like opening multiple files at once

    local file_name =  strip_trailing_pathsep(current_path_files[current_selected_file].name)
    for i = #marked_files , 1 , -1 do 
        
        if file_name == marked_files[i]  then
            table.remove(marked_files, i) 
--            core.log("unmarked  ".. file_name)
            return
        end
    end

    if current_path_file_hash_map[  file_name ] ~= nil then
        marked_files[#marked_files+1] = file_name 
  --      core.log("file marked "..file_name)
    else
        core.warn("file does not exist "..file_name)
    end
end
local function unmark_all()
    marked_files = {}
end

local function move_file_cursor_magnitudes(direction) -- this is a faster way to navigate big directoreis 
    local previous_selected_file = current_selected_file
    if direction == "up" then
        local next_selected_file = current_selected_file - cursor_move_magnitude

        if previous_selected_file == 2 then
            current_selected_file = #current_path_files
        elseif next_selected_file <= 2 then
            current_selected_file = 2
        else
            current_selected_file = next_selected_file
        end
    else
        local next_selected_file = current_selected_file + cursor_move_magnitude

        if previous_selected_file == #current_path_files then
            current_selected_file = 2
        elseif next_selected_file >= #current_path_files then
            current_selected_file = #current_path_files
        else
            current_selected_file = next_selected_file
        end
    end
    scroll_to_cursor_pos()
end

local function move_file_cursor(direction) 
    if direction == "up" then
        current_selected_file = current_selected_file - 1
        
        if current_selected_file < 2 then
            current_selected_file = #current_path_files
            
        end
        scroll_to_cursor_pos()
    else
        current_selected_file = current_selected_file + 1
            
        if current_selected_file > #current_path_files then
            current_selected_file = 2
           
        end
        scroll_to_cursor_pos()
    end
end

local function reset_current_dir_state() -- this is called when the direcotry path does not change
    global_match_string = ""
    unmark_all()
    get_directory_files()
    current_selected_file = 2 
    scroll_abs(0 )
end

local function reset_new_direcotry_state() -- this is called when the direcotry path changes
    global_match_string = ""
    unmark_all()
    update_dirwatcher_path()
    get_directory_files()
    current_selected_file = 2 
    scroll_abs(0 )
end

local function move_to_previous_directory()
    
   if current_path ~= previous_path then

        local temp_current_path =  current_path
        current_path = previous_path
        previous_path = temp_current_path
        
        reset_new_direcotry_state()
        
   end
end

local function move_directory_back()
    previous_path = current_path
    current_path = current_path:gsub("[^"..PATHSEP.."]+$","")
    current_path = current_path:sub(1, #current_path-1) 
    
    
    if PLATFORM == Windows then
        if #current_path == 2 then
            current_path = core.project_dir
        end
    else
        if #current_path <= 0 then
            current_path = core.project_dir
        end
    end
    
    reset_new_direcotry_state()

end

local function open_all_marked_filess ()
    for i=1, #marked_files do --  opening directories is not supported because it does not make logical sense 
        if current_path_file_hash_map[  marked_files[i] ] ~= nil then
            if current_path_files[ current_path_file_hash_map[  marked_files[i] ] ].type == "file" then
                core.root_view:open_doc(core.open_doc( current_path .. PATHSEP .. current_path_files[ current_path_file_hash_map[  marked_files[i] ] ].name ))
            end
        end
    end
end

local function action_on_file()
    if #marked_files <= 0 then -- For now only batch opening files is supported but there will be more in the future with thsi framework
        if current_path_files[current_selected_file].type == "dir" then
            previous_path = current_path
            local next_dir = string.sub(current_path_files[current_selected_file].name,1,#current_path_files[current_selected_file].name-1)
            current_path = current_path..PATHSEP..next_dir
            reset_new_direcotry_state()
        elseif current_path_files[current_selected_file].type == "file" then
            core.root_view:open_doc(core.open_doc(current_path..PATHSEP..current_path_files[current_selected_file].name   ))
            core.set_active_view( dirview() )
        end
    else
        open_all_marked_filess()
        core.set_active_view( dirview() )
    end
end

local function create_new_file() -- file creating function
      core.command_view:enter(current_path,{
      submit = function(text)
        if #text > 0 then
        
           local processed_text = strip_spaces_from_both_sides(text)
           
           if string.match(processed_text,"[/\\]+$") ~= nil then
              local dir_name = string.gsub(processed_text,"[/\\]+$","")
              dir_name = string.gsub(dir_name ,"%s+$","")
              if current_path_file_hash_map[dir_name] == nil then
                    local err = system.mkdir(current_path..PATHSEP..dir_name)      
                    if not err then
                        core.warn("failed to create directory")
                    end
                else 
                    core.warn("directory already exists")
              end
           else
                
                if current_path_file_hash_map[processed_text] == nil then
                    local file , err = io.open(current_path..PATHSEP..processed_text,"w")
                    if file == nil then
                        core.warn("failed to create file")
                    else 
                        io.close(file)
                    end
                    
                else
                    core.warn("file already exists")
                end
           end

        end
        
      end,
      

      cancel = function()
        
      end
    })
end

local function incrimental_scaling(direction) -- this is for scaligng the window size itself 
    if dirview_visible then
        if direction == "more" then
            if not compile_command_current_view then
                dirview_proportional_current_size = dirview_proportional_current_size + dirview_scale_incriment
            
                if dirview_proportional_current_size > 0.90 then
                    dirview_proportional_current_size = 0.93
                end
                dirview_dest_size  = common.round( core.root_view.size.y * dirview_proportional_current_size )
            else
                compile_commandview_proportional_current_size = compile_commandview_proportional_current_size + dirview_scale_incriment
                            
                if compile_commandview_proportional_current_size > 0.90 then -- about 90 procent of the screen heights 
                    compile_commandview_proportional_current_size = 0.93
                end

                compile_commandview_dest_size  = common.round( core.root_view.size.y * compile_commandview_proportional_current_size )
                dirview_proportional_current_size = compile_commandview_proportional_current_size
            end
            
        else
            if not compile_command_current_view then
                
                dirview_proportional_current_size = dirview_proportional_current_size - dirview_scale_incriment
            
                if dirview_proportional_current_size < 0.10 then
                    dirview_proportional_current_size = 0.05
                end
                
                dirview_dest_size  = common.round( core.root_view.size.y * dirview_proportional_current_size )
            else
                compile_commandview_proportional_current_size = compile_commandview_proportional_current_size - dirview_scale_incriment
                            
                if compile_commandview_proportional_current_size < 0.10 then 
                    compile_commandview_proportional_current_size = 0.05
                end
                
                compile_commandview_dest_size  = common.round( core.root_view.size.y * compile_commandview_proportional_current_size )
                dirview_proportional_current_size = compile_commandview_proportional_current_size
            end
        end
    end
end

-- direcotry editor initilization stuff 

core.status_view:add_item( -- status bar sugar
 {
    predicate = dirview,
    name = "dirview:current_path",
    alignment = statusview.Item.LEFT,
    get_item = function()
        if not project_mode_active then
            return { dir_list_color , " - " , current_path , dir_type_color ," | ", file_type_color , #current_path_files-1 , ":"  ,current_selected_file-1  ,dir_type_color ," | ",file_type_color ,"marked files ",  #marked_files }
        else
            return {file_type_color," ","- Project Mode   ", special2_type_color ,"TOTAL projects : ",#structure_of_projects["TOTALS"] }
        end
    end,
    separator = statusview.separator2,
    tooltip = "status info"
})
core.status_view:add_item( -- status bar sugar
 {
    predicate = dirview,
    name = "dirview:current_project",
    alignment = statusview.Item.RIGHT,
    get_item = function()
        if not currently_active_project.active then
            return { special_type_color , "Active Project - ","None"  }
        else
            return { special_type_color , "Active Project - ",currently_active_project.name  }
        end
    end,
    separator = statusview.separator2,
    tooltip = "current project"
})
core.status_view:add_item( -- status bar for compile command
 {
    predicate = text_buffer_view,
    name = "dirview:compile_command",
    alignment = statusview.Item.LEFT,
    get_item = function()
        return { file_type_color , "compile command process active ",special_type_color ,compile_command_process_active and "active" or "disabled"  }
    end,
    separator = statusview.separator2,
    tooltip = "compile command"
})

dir_watcher:watch(current_path,true)  
get_directory_files()
local view = dirview()
local node = core.root_view:get_active_node()
view.node = node:split("down",  view, {y = true}, true)
dirview_visible = false

core.add_thread(function()
    while true do    
        local change = dir_watcher:check(function() 
        if dirview_visible and not project_mode_active then
                get_directory_files() 
            
        end
        end)
        coroutine.yield(0.01)
    end
    
end)

local function toggle_collapse()  -- closing 
    if dirview_visible == true then
        
        if compile_command_current_view then
            compile_commandview_dest_size = 0 
        else
            dirview_dest_size = 0
        end
            
        if last_active_file ~= nil then
            if core.root_view.root_node:get_node_for_view(last_active_file) ~= nil then
                core.set_active_view( last_active_file  )
            end
        else 
            core.set_active_view( core.root_view  )
        end
        dirview_visible = false
    else 
        
        if compile_command_current_view then
            compile_commandview_dest_size = common.round( core.root_view.size.y * dirview_proportional_current_size)
        else
            dirview_dest_size = common.round( core.root_view.size.y * dirview_proportional_current_size)
        end
        
        core.set_active_view( get_active_swap_view() )
        dirview_visible = true
    end
end


local function toggle_focus() -- basic
   if is_current_view_owned_by_self()then
        if last_active_file ~= nil then
            if core.root_view.root_node:get_node_for_view(last_active_file) ~= nil then
                core.set_active_view( last_active_file  )
            end
        end
    elseif not is_current_view_owned_by_self() and dirview_visible == true then
        core.set_active_view( get_active_swap_view() )
    end
end

local old_set_active_view = core.set_active_view -- function global hook
function core.set_active_view(view)
    old_set_active_view(view)
    if core.active_view:is(docview) then
        last_active_file = core.active_view
    end
end

local function delete_file() -- main file deletion function
    local prompt_text = "" 
    local abs_file_path = current_path .. PATHSEP .. current_path_files[current_selected_file].name 
    if current_path_files[current_selected_file].type == "file" or current_path_files[current_selected_file].type == "dir" then
        if current_path_files[current_selected_file].type == "file" then
            prompt_text = "Remove "..'"' .. current_path_files[current_selected_file].name..'"' .. " y/n"
        elseif current_path_files[current_selected_file].type == "dir" then
            local temp_path_file_count = system.list_dir(abs_file_path)
            if #temp_path_file_count == 1 then
                prompt_text = "Remove " .. #temp_path_file_count .. " file and  " ..'"'.. current_path_files[current_selected_file].name..'"' .. " y/n"
            else
                prompt_text = "Remove " .. #temp_path_file_count .. " files and  " ..'"'.. current_path_files[current_selected_file].name..'"' .. " y/n"
            end
        end
        core.command_view:enter(prompt_text,{
        submit = function(text)
            if text == "yes" or text == "y" then
                if current_path_files[current_selected_file].type == "file" then
                    local removed, error = os.remove(abs_file_path)
                    if not removed then
                        core.warn("Failed to remove file ".. current_path_files[current_selected_file].name )
                        return
                    end
                    move_file_cursor("up")
                elseif current_path_files[current_selected_file].type == "dir" then
                    abs_file_path = abs_file_path:gsub("[/\\]+$","")
                    local deleted, error, path = common.rm(abs_file_path, true)
                    if not deleted then
                        core.error("Error: %s - \"%s\" ", error, path)
                        return
                    end
                    move_file_cursor("up")
                    
                end
            end
        end
        })
    end
end

local function search_for_file_in_dir() -- clever fuzzy searching file function in current dir
    local last_selected_file = current_selected_file
    core.command_view:enter("Search",{
        suggest = function(text)
        
        if #text > 0 and #current_path_file_name_array > 0  then
            local suggested_file_name = common.fuzzy_match(current_path_file_name_array,text,false)
            local file_index = current_path_file_hash_map[suggested_file_name[1]]
            if file_index ~= nil then 
                current_selected_file = file_index 
                scroll_to_cursor_pos()
            end
        end
      end,
      
      submit = function(text) end,
      
      cancel = function()
        current_selected_file = last_selected_file
        scroll_to_cursor_pos()
      end
    })
end

local function filter_files_by_regex() -- command promt for regex_filter
    
    core.command_view:enter("Filter",{
        suggest = function(text)
        
        if #text > 0 then
            global_match_string = text
            regex_filter("file",text)
            current_selected_file = 2 
            scroll_abs(0 )   
        else
            global_match_string = ""
        end
        
        
      end,
      submit = function(text)
            if #text <= 0 then
                reset_current_dir_state()
            end
      end,
      
      cancel = function()
        global_match_string = ""
        get_directory_files()
        current_selected_file = 2 
        scroll_abs(0 )   
      end
    })
    
end

local function rename_a_file()
    local old_filename =  strip_trailing_pathsep(current_path_files[current_selected_file].name)
    core.command_view:enter("Rename "..current_path_files[current_selected_file].name,{ 
        text = old_filename,
        submit = function(text)
            if #text > 0 then
                local processed_string = strip_spaces_from_both_sides(text)
                processed_string = strip_trailing_pathsep(processed_string)
                if current_path_file_hash_map[processed_string] ~= nil then
                    core.warn("File already exists")
                else
                    local res, err = os.rename(current_path..PATHSEP.. old_filename , current_path..PATHSEP..processed_string)
                    if not res then
                        core.warn("failed to rename file")
                    end
                end
            end
      end,

    })

end

-- DIRECTORY EDITOR  SECTION END 

-- PROJECTS - SECTION START

local function open_project_from_path(dir_path_abs)
  if core.set_project_dir(dir_path_abs, core.on_quit_project) then
    core.root_view:close_all_docviews()
    --core.reload_customizations()
    --update_recents_project("add", dir_path_abs)
    core.add_project_directory(dir_path_abs)
    core.on_enter_project(dir_path_abs)
  end
end

local function debug_viz_project_file_in_memory()
    for top_key, value in pairs(structure_of_projects) do
        for i=1 , #structure_of_projects[top_key] do 
            for key, value in pairs( structure_of_projects[top_key][i] ) do 
                    local debug_file = io.open("DEbug FILE ","a+") 
                    debug_file:write(top_key.." "..i.." "..key.." - "..value.."\n")
                    debug_file:close()
            end 
        end
    end
    
    for key, value in pairs( structure_of_projects["PIEXISTS@"] ) do
        local debug_file = io.open("DEbug FILE ","a+") 
        debug_file:write(key.." - "..value.."\n")
        debug_file:close()
    end
end
  
local function write_project_file_from_memory()
  local Project_file = io.open(USERDIR..PATHSEP.."DIREZ_Projects_File_"..PLATFORM,"w") 
  local comment = "/-/- "
  local SEPERATOR = "|,|"  
  Project_file:write(comment.."  THIS FILE SHOULD NOT BE EDITED OR ELSE THE PROGRAM WILL CRASH".."\n")
  Project_file:write(comment.."  RECENTLY OPENED PROJECTS".."\n")
  
  for i=1,  #structure_of_projects["RECENTS"] do
        if structure_of_projects["RECENTS"][i] ~= nil then
            for key, value in pairs(structure_of_projects["RECENTS"][i]) do
                Project_file:write("RECENTS"..SEPERATOR..key..SEPERATOR..value.."\n")
            end
        end
  end
  Project_file:write(comment.."  ALL PROJETS".."\n")
  for i=1,  #structure_of_projects["TOTALS"] do
     local totals_string_constructor = ""
     if structure_of_projects["TOTALS"][i] ~= nil then
        for key, value in pairs(structure_of_projects["TOTALS"][i]) do
            totals_string_constructor = totals_string_constructor..SEPERATOR..key..SEPERATOR..value 
        end
        Project_file:write("TOTALS"..totals_string_constructor.."\n")
        Project_file:write("PIEXISTS@"..SEPERATOR..structure_of_projects["TOTALS"][i]["NAME"].."\n")
     end
  end
  
    Project_file:close()
end

local function remove_a_project_from_recents(name)
    for i = 1 , #structure_of_projects["RECENTS"]  do
        if structure_of_projects["RECENTS"][i ]["NAME"] == name then
            table.remove( structure_of_projects["RECENTS"], i )
        end
    end
end

local function add_new_project_to_recents(name)
    local RECENTS_MAX = 5
--    local index = #structure_of_projects[ projects_data[1] ] + 1
    remove_a_project_from_recents(name)
    if #structure_of_projects["RECENTS"] < RECENTS_MAX then
        
        local index = #structure_of_projects[ "RECENTS" ] + 1
        structure_of_projects["RECENTS"][index] = {}
        structure_of_projects["RECENTS"][index ]["NAME"] = name
    else
        table.remove( structure_of_projects["RECENTS"], 1 )
        
        local index = #structure_of_projects[ "RECENTS" ] + 1
        structure_of_projects["RECENTS"][index] = {}
        structure_of_projects["RECENTS"][index ]["NAME"] = name
    end

    write_project_file_from_memory()
    
end

local function get_project_index(name)
   return structure_of_projects["PIEXISTS@"][name]     
end

local function get_current_date()
    return os.date("%Y:%m:%d %H:%M")
end

local function parse_project_structure_into_drawable_data() -- current_path_files is used for displaying the project mode info as sort of a text_buffer 
    
    current_path_files = {}
    current_path_file_name_array = {}
    current_path_file_hash_map = {}
    
    current_path_files[#current_path_files+1] = {type_info = "Project count  -  "..#structure_of_projects["TOTALS"], name = "", type = "NaN" ,color = special_type_color , type_color = file_type_color}
    if #structure_of_projects["RECENTS"] > 0 then
        current_path_files[#current_path_files+1] = {type_info = "Recently opened projects  -  ", name = "", type = "" ,color = dir_type_color , type_color = file_type_color}
    end
    for i = #structure_of_projects["RECENTS"] , 1 , -1  do
        if structure_of_projects["RECENTS"] ~= nil then
        
            local project_draw_info = {type_info = "", name = "", type = "" ,color = 0 , type_color = 0}     
            local recent_project_name = structure_of_projects["RECENTS"][i]["NAME"]
            project_draw_info.name = recent_project_name
            local recent_project_index = get_project_index(recent_project_name)
            local recent_project_path = ""
            local recent_project_metadata = ""
            if recent_project_index  ~= nil then
                recent_project_path = structure_of_projects["TOTALS"][recent_project_index]["PATH"]
                recent_project_metadata = structure_of_projects["TOTALS"][recent_project_index]["METADATA"]
            end
                
            project_draw_info.type_info = "    - "..recent_project_metadata.."  "..recent_project_path.." ->"
            project_draw_info.type = "RECENTS"
            project_draw_info.color = special_type_color
            project_draw_info.type_color = special_type_color
            
            current_path_files[#current_path_files+1] = project_draw_info
        end

    end
    if #structure_of_projects["TOTALS"] > 0 then
        current_path_files[#current_path_files+1] = {type_info = "Projects  -  ", name = "", type = "NaN" ,color = dir_type_color , type_color = file_type_color}
    end
    for i=1,  #structure_of_projects["TOTALS"] do
        if structure_of_projects["TOTALS"][i] ~= nil then
            local project_draw_info = {type_info = "", name = "", type = "" ,color = 0 , type_color = 0}     
    
            local project_name = structure_of_projects["TOTALS"][i]["NAME"]
    
            local project_path = structure_of_projects["TOTALS"][i]["PATH"]
    
            local project_metadata = structure_of_projects["TOTALS"][i]["METADATA"]
    
            project_draw_info.color = file_type_color
            project_draw_info.type_color = special_type_color
    
            project_draw_info.type_info = "    - "..project_metadata.." "..project_path.." -> "
            project_draw_info.name = project_name
    
            current_path_file_name_array[#current_path_file_name_array+1] = project_name
            current_path_file_hash_map[project_name] = #current_path_files+1
    
            current_path_files[#current_path_files+1] = project_draw_info
        end

    end
    
    if #current_path_files <= 2 then
        current_path_files[#current_path_files+1] = {type_info = "There are currently no projects  -  ", name = "", type = "NaN" ,color = dir_type_color , type_color = file_type_color}
    end
end

local function reset_current_project_mode_state() 
    unmark_all()
    parse_project_structure_into_drawable_data()
    current_selected_file = 2 
    scroll_abs(0 )
end

local function toggle_project_mode()    

   project_mode_active = not project_mode_active
   if project_mode_active == false then
        get_directory_files()
   else
        reset_current_project_mode_state() 
   end
end

local function wrtie_a_new_project_to_structure(path,name)
    structure_of_projects["TOTALS"][#structure_of_projects["TOTALS"]+1] = {
        ["PATH"] = path,
        ["NAME"] = name,
        ["METADATA"] = get_current_date(),
        
    }
    structure_of_projects[ "PIEXISTS@" ][name] = #structure_of_projects["TOTALS"]
    write_project_file_from_memory()
end


local function close_currently_activet_project()
    if currently_active_project.active ==  true then
        currently_active_project.name = ""
        currently_active_project.path = ""
        currently_active_project.current_active_files = {}
        currently_active_project.active = false 
        
        current_path =  last_path_before_active_project
        
        if core.set_project_dir(last_path_before_active_project, core.on_quit_project) then
            core.root_view:close_all_docviews()
            core.on_enter_project(last_path_before_active_project)  
        end
        
    end
end

local function delete_a_project_from_structure(name)
    if currently_active_project.active == true and currently_active_project.name == name then
        close_currently_activet_project()
    end
    structure_of_projects["TOTALS"][ get_project_index(name) ] = nil 
    structure_of_projects[ "PIEXISTS@" ][name] = nil
    remove_a_project_from_recents(name)
    write_project_file_from_memory()
        
end

local function delete_a_existing_project()
  if get_project_index(  current_path_files[current_selected_file].name ) ~= nil then
        core.command_view:enter("delete project "..current_path_files[current_selected_file].name.." y/n",{ 
        submit = function(text)
            if #text > 0 then
                if text == "yes" or text == "y" then
                    delete_a_project_from_structure(current_path_files[current_selected_file].name)
                    if project_mode_active  then
                        reset_current_project_mode_state() 
                    end
                end
            end
        end,
        
        })
    else
        core.warn("not a project")
    end
end

local function create_a_new_project()
    
    core.command_view:enter("path || name",{ 
        text = current_path.." || ",
        submit = function(text)
            if #text > 0 then
                local project_data = {}
                for elem in text:gmatch("[^||]+") do
                    local processed_string = strip_spaces_from_both_sides(elem)
                    processed_string = strip_trailing_pathsep(processed_string)
                    project_data[#project_data+1] = processed_string
                    
                end
                if #project_data ~= 2  then
                    core.warn("invalid fields")
                else
                
                    if system.list_dir( project_data[1] ) ~= nil then
                        if get_project_index( project_data[2] ) == nil  then
                            wrtie_a_new_project_to_structure(project_data[1],project_data[2])
                            reset_current_project_mode_state() 
                        else
                            core.warn(" project with this name already exists ")
                        end
                    else
                        core.warn("invalid directory ")
                    end
                end
                    
            end
      end,

    })
end



local function set_a_project_active_as_current_project()
    if get_project_index(  current_path_files[current_selected_file].name ) ~= nil then
        if currently_active_project.name ~= current_path_files[current_selected_file].name then
            
            local project_index = get_project_index(current_path_files[current_selected_file].name)
            currently_active_project.name = structure_of_projects["TOTALS"][project_index]["NAME"]
            currently_active_project.path = structure_of_projects["TOTALS"][project_index]["PATH"]
            currently_active_project.current_active_files = {}
            currently_active_project.active = true 
            
            last_path_before_active_project = current_path
            current_path = currently_active_project.path
            add_new_project_to_recents(currently_active_project.name)
            open_project_from_path(currently_active_project.path)
            toggle_project_mode()    
        else
            core.warn("project is already active")
        end
    else
        core.warn("not a project")
    end
end

local function parse_project_file_into_memory()
  local projects_file = io.open(USERDIR..PATHSEP.."DIREZ_Projects_File_"..PLATFORM,"r") 
  --local projects_file = io.open("Fake_Project_file","r")
  local seperator = "|,|"  
  local lineIndex = 0
  if projects_file ~= nil then
    for  line  in projects_file:lines() do
            lineIndex = lineIndex + 1 
            local projects_data  = {}
            if line:find("/-/-",1,true) ~= nil then
                goto end_of_loop
            end
            for elem in  line:gmatch("[^"..seperator.."]+") do 
                projects_data[#projects_data+1] = elem
                
            end
            if #projects_data <= 1 then
                goto end_of_loop
            end
            if string.find(projects_data[1],"@",1,true) ~= nil then
            
                structure_of_projects[ projects_data[1] ][projects_data[2]] = #structure_of_projects["TOTALS"]
            else
            
                local index = #structure_of_projects[ projects_data[1] ] + 1
                structure_of_projects[ projects_data[1] ][ index  ] = {}
                for i=1 , math.floor(#projects_data/2-0.5) do 
            
                    structure_of_projects[ projects_data[1] ][ index  ][ projects_data[i*2 ] ] = projects_data[i*2+1]                    
                end
            end
            
            ::end_of_loop::
        end
    
    projects_file:close()
    end
end



-- PROJECT INIT 

local projects_FIle_test = io.open(USERDIR..PATHSEP.."DIREZ_Projects_File_"..PLATFORM,"r")
if projects_FIle_test == nil then
  local projects_file = io.open(USERDIR..PATHSEP.."DIREZ_Projects_File_"..PLATFORM,"w")
  projects_file:close()
else
    projects_FIle_test:close()
end
parse_project_file_into_memory()

-- compile command highlighting 

style.syntax["DIREZ_error"] = cc_error_color -- DIREZ prefix to avoid name conflicts namespace it 
style.syntax["DIREZ_warning"] = cc_warning_color
style.syntax["DIREZ_numbers"] = cc_number_color
style.syntax["DIREZ_path"] = cc_path_color
style.syntax["DIREZ_text"] = cc_text_color
style.syntax["DIREZ_succsess"] = cc_success_color
style.syntax["DIREZ_special"] = cc_special_color

syntax.add {
  name = "direz_compile_command",   files = { "%.direz_compile_command$", },   comment = "",   block_comment = {""},
  patterns = {

   {regex = "(?i)compiled" , type = "DIREZ_special"},
   {regex = "(?i)compilation" , type = "DIREZ_special"},
   {regex = "(?i)finished" , type = "DIREZ_succsess"},
   {regex = "(?i)success" , type = "DIREZ_succsess"},
   {regex = "(?i)failed" , type = "DIREZ_error"},
   {regex = "(?i)failed" , type = "DIREZ_error"},
   {regex = "(?i)error" , type = "DIREZ_error"},
   {regex = "(?i)terminated" , type = "DIREZ_error"},
   {regex = "(?i)warning" , type = "DIREZ_warning"},
   {pattern  = "%d", type = "DIREZ_numbers"},
   {pattern = "[%w]*[/\\]+[%w]+[/\\]"  , type = "DIREZ_path"},
   {pattern =  "[a-zA-Z]" ,type = "DIREZ_text" }, 
   
  },
  symbols = {}
}

compile_command_view.doc.filename = "compile_command_view.direz_compile_command" -- asigning syntax highlighing in this dumbass way of naming the document
compile_command_view.doc:reset_syntax()

-- COMPILE COMMAND   

local function compile_command_command_processing(command)
    local special_vars = {  -- little custom convenicence variable preprocessing  -- for now its just these more will get added once more uses are found for this 
        {"!curpath","cd "..'"'..current_path..'"'.."\n "}  ,
        {"!projpath","cd "..'"'..currently_active_project.path..'"'.."\n "}
    }
    for i =1 , #special_vars do 
       command = command:gsub(special_vars[i][1],special_vars[i][2]) 
    end
    core.log(command)
    return command
end

local function swap_compile_mode_view()
    local small_size = 0.1
    if dirview_visible then
        compile_command_current_view = not compile_command_current_view    
        if compile_command_current_view then
            compile_commandview_dest_size = common.round( core.root_view.size.y * dirview_proportional_current_size )
            dirview_dest_size  = 0 --common.round( core.root_view.size.y * small_size )
            core.set_active_view( get_active_swap_view()  )
        else
            compile_commandview_dest_size = 0 --common.round( core.root_view.size.y * small_size  )
            dirview_dest_size  = common.round( core.root_view.size.y * dirview_proportional_current_size )
            core.set_active_view( get_active_swap_view() )
        end
    end
end

local function write_to_compile_command_process_stdin(command)
   return compile_command_shell_process:write(command) 
end

local function exec_compile_command(compile_command_command)
    
    local written , errmsg , errcode = write_to_compile_command_process_stdin(compile_command_command)
    
    if written ==  nil then
        core.log(" write error " .. written.." "..errmsg.." "..errcode )
        return
    end

    local read_began = false
    local compile_command_data_buff = ""
    local data_buff_size = 0
    compile_command_process_active = true
    compile_command_view.doc:clear_from_buffer(1, 1, math.huge , math.huge )
    
    core.add_thread(function()
        while compile_command_process_active do
            local data , err =  compile_command_shell_process:read_stdout(4096)
            if data and #data > 0  then
                
                compile_command_view.doc:write_to_buffer( #compile_command_view.doc.lines , #compile_command_view.doc.lines[#compile_command_view.doc.lines] , data)
                compile_command_view.doc:set_selections(1, #compile_command_view.doc.lines , #compile_command_view.doc.lines[#compile_command_view.doc.lines])
                
            elseif err  then
                core.log("err "..err)
                break
            end
            coroutine.yield(0.1)
            
        end
    end)
end

local function exit_running_compile_command_process()
    if compile_command_process_active == true then
        compile_command_shell_process:terminate()
        compile_command_process_active = false
        compile_command_view.doc:write_to_buffer( #compile_command_view.doc.lines , #compile_command_view.doc.lines[#compile_command_view.doc.lines] , "\n Terminated")
    end
end

local function clear_compile_command_shell_buff()
    compile_command_view.doc:clear_from_buffer(1, 1, math.huge , math.huge )
    compile_command_view.doc:set_selections(1, #compile_command_view.doc.lines , #compile_command_view.doc.lines[#compile_command_view.doc.lines])
end

local function add_to_compile_command_stack(text)
    local max_stack_size = 25
    
    if compile_command_last_command_stack[#compile_command_last_command_stack] ~= text then
        compile_command_last_command_stack[#compile_command_last_command_stack+1] = text
    end
    if #compile_command_last_command_stack > max_stack_size then
        table.remove(compile_command_last_command_stack,1)
    end
end

local function enter_compile_command(pre_text)
    
    core.command_view:enter("Compile command",{
      text = pre_text ,
      suggest = function (text)                 
        return common.fuzzy_match(compile_command_last_command_stack,text,false)
      end,
      submit = function(text)
        if #text > 0 and #current_path_file_name_array > 0  then
            compile_command_last_command = text
            add_to_compile_command_stack(text)
            if not compile_command_process_active then
                exec_compile_command(compile_command_command_processing(text.."\n")) 
            else 
                local written , errmsg , errcode = write_to_compile_command_process_stdin(compile_command_command_processing(text.."\n"))
                if written ==  nil then
                    core.log(" write error " .. written.." "..errmsg.." "..errcode )    
                end 
            end
            if not dirview_visible then
                toggle_collapse()
            end
            if not compile_command_current_view then
               swap_compile_mode_view() 
            end
        end
      end,
    })
    
end
        
-- KEYBINDS and MAPPINGS 

keymap.add {
    
    ["ctrl+shift+w"] = "direz:clear_compile_command_shell_buff",
}

keymap.add { -- main keybinding hub  this has a lot of keybinds
    ["ctrl+shift+x"] = "direz:excecute_file_from_directory",
    ["ctrl+shift+c"] = "direz:exit_running_compile_command_process",
    ["ctrl+shift+o"] = "direz:swap_compile_command_view",
    ["shift+return"] = "direz:enter_compile_command",
    ["ctrl+shift+j"] = "direz:scroll_left_horrizontally",
    ["ctrl+shift+k"] = "direz:scroll_right_horrizontally",
    ["ctrl+shift+w"] = "direz:jump_to_project_dir",
    ["ctrl+alt+shift+p"] = "direz:toggle_project_mode",
    ["ctrl+r"] = "direz:rename_a_file",
    ["ctrl+w"] = "direz:reset_current_dir_state",
    ["ctrl+m"] = "direz:filter_files",
    ["ctrl+s"] = "direz:unmark_all",
    ["ctrl+x"] = "direz:mark_a_file",
    ["ctrl+d"] = "direz:delete_file",
    ["ctrl+'"] = "direz:move_to_previous_directory",
    ["ctrl+shift+n"] = "direz:create_new_file_in_current_dir",
    ["ctrl+f"] = "direz:search_for_file_in_dir",
    ["ctrl+shift+alt+l"] = "direz:incrimental_scaling_more",
    ["ctrl+shift+alt+;"] = "direz:incrimental_scaling_less",
    ["up"]          = "direz:up",
    ["ctrl+i"]          = "direz:toggle_focus",
    ["down"]        = "direz:down",
    ["return"]        = "direz:action_on_file",
    ["backspace"]        = "direz:move_directory_back",
    ["ctrl+["]        = "direz:magnitude_up",
    ["ctrl+]"]        = "direz:magnitude_down",
    ["ctrl+u"]        = "direz:toggle_collapse",
    ["ctrl+shift+="] = "direz:increase_content_scale",
    ["ctrl+shift+-"] = "direz:decrease_content_scale",
}

command.add(nil, { -- uncondisional function
    ["direz:rename_a_file"] = function()
        rename_a_file()
    end,
    ["direz:toggle_focus"] = function()
        toggle_focus()
    end,
    ["direz:toggle_collapse"] = function()
        toggle_collapse()
    end,
    ["direz:enter_compile_command"] = function()
        enter_compile_command(compile_command_last_command)
    end,

})

command.add(text_buffer_view,{ -- only for compile command view 
    ["direz:exit_running_compile_command_process"] = function()
        exit_running_compile_command_process()
    end,
    ["direz:clear_compile_command_shell_buff"] = function()
        clear_compile_command_shell_buff()
        
    end,
})

command.add(is_current_view_owned_by_self(),{ -- both owned views 
    ["direz:incrimental_scaling_more"] = function()
        incrimental_scaling("more")
    end,
    ["direz:incrimental_scaling_less"] = function()
        incrimental_scaling("less")
    end,
    ["direz:swap_compile_command_view"] = function()
        swap_compile_mode_view()
    end,
})

command.add(dirview ,{ -- only on focus tied to dirview
   ["direz:excecute_file_from_directory"] = function()
    if not project_mode_active then 
        enter_compile_command("!curpath".."."..PATHSEP..'"'..current_path_files[current_selected_file].name..'"')
    end
    end,
   ["direz:scroll_left_horrizontally"] = function()
        scroll_horizontally("left")
   end,
   ["direz:scroll_right_horrizontally"] = function()
        scroll_horizontally("right")
   end,
   ["direz:close_currently_activet_project"] = function()
        close_currently_activet_project()     
   end,
   ["direz:jump_to_project_dir"] = function()
    if currently_active_project.active == true then 
        current_path = currently_active_project.path 
        reset_new_direcotry_state()
    end
    end,
  ["direz:toggle_project_mode"] = function()
          toggle_project_mode()    
  end,
  ["direz:reset_current_dir_state"] = function()
    if not project_mode_active then
          reset_current_dir_state()    
      else
          reset_current_project_mode_state() 
      end
  end,
  ["direz:filter_files"] = function()
    if not project_mode_active then
          filter_files_by_regex()  
      end  
  end,
  ["direz:mark_a_file"] = function()
    if not project_mode_active then
            mark_a_file()
    end
  end,
  ["direz:unmark_all"] = function()
    if not project_mode_active then
        unmark_all()   
    end
  end,
  ["direz:delete_file"] = function()
    if not project_mode_active then
        delete_file()        
    else
        delete_a_existing_project()
    end
  end,
  ["direz:create_new_file_in_current_dir"] = function()
    if not project_mode_active then
        create_new_file()
    else
        create_a_new_project()
    end
  end,
  ["direz:move_to_previous_directory"]  = function()
    if not project_mode_active then
        move_to_previous_directory()
    end
  end,
  ["direz:search_for_file_in_dir"] = function()
        search_for_file_in_dir()    
  end,
  ["direz:increase_content_scale"] = function()
        change_content_scale("increase")  
  end,
  ["direz:decrease_content_scale"] = function()
        change_content_scale("decrease")
  end,
  ["direz:up"] = function()
        move_file_cursor("up")
  end,
  ["direz:down"] = function()
        move_file_cursor("down")
  end,
  ["direz:magnitude_up"] = function()
        move_file_cursor_magnitudes("up")
  end,
  ["direz:magnitude_down"] = function()
        move_file_cursor_magnitudes("down")
  end,
  ["direz:action_on_file"] =  function()
    if not project_mode_active then
        action_on_file()
    else
        set_a_project_active_as_current_project()
    end
  end,

  ["direz:move_directory_back"] =  function()
    if not project_mode_active then
        move_directory_back()
    end
  end,
    
})


<html>
<body>
<!--StartFragment--><html><head></head><body>
<h1>🧩 Andromeda Plugin Development Guide</h1>
<p><strong>Plugin directory:</strong><br>
<code inline="">/assets/plugins/</code></p>
<p>Want to create your own plugin for <strong>Andromeda</strong>? You’re in the right place!</p>
<hr>
<h2>🧠 Prerequisites</h2>
<p>Before starting, make sure you:</p>
<ul>
<li>
<p>Have at least <strong>basic knowledge of Lua</strong> scripting.</p>
</li>
</ul>
<hr>
<h2>🚀 Starter Plugin Template</h2>
<p>If you’re unsure how a plugin is structured, here’s a minimal working example:</p>
<pre><code class="language-lua">local P = {}

-- Required fields
P.plugin_name = "My plugin"
P.plugin_type = "manipulate"

-- Optional fields
P.dialog_fields = {}
P.plugin_info = {
    author = "me",
    description = "This is an example plugin."
}

function on_apply(notes)
    print("Hello, Andromeda!")
end

P.on_apply = on_apply
return P
</code></pre>
<p>💡 <strong>Tip:</strong> You can use this template as a base for your custom plugins.</p>
<hr>
<h2>⚙️ Plugin Fields Reference</h2>
<h3><code inline="">P.plugin_name : string</code></h3>
<ul>
<li>
<p><strong>Required.</strong></p>
</li>
<li>
<p>The display name shown in the menu bar and dialog window title.</p>
</li>
</ul>
<h3><code inline="">P.plugin_type : string</code></h3>
<ul>
<li>
<p><strong>Required.</strong></p>
</li>
<li>
<p>Defines the plugin category.</p>
</li>
<li>
<p>Must be one of:</p>
<ul>
<li>
<p><code inline="">"manipulate"</code></p>
</li>
<li>
<p><code inline="">"generate"</code></p>
</li>
</ul>
</li>
</ul>
<h3><code inline="">P.plugin_info : table</code></h3>
<ul>
<li>
<p><strong>Optional.</strong></p>
</li>
<li>
<p>Describes the plugin in more detail.</p>
<pre><code class="language-lua">P.plugin_info = {
    author = "me",
    description = "Adds sparkle to your MIDI data."
}
</code></pre>
</li>
</ul>
<h3><code inline="">P.dialog_fields : table</code></h3>
<ul>
<li>
<p><strong>Optional.</strong></p>
</li>
<li>
<p>Defines UI input fields for your plugin.</p>
</li>
<li>
<p>If <strong>undefined or empty</strong>, the plugin runs immediately when selected.</p>
</li>
</ul>
<hr>
<h2>🧱 <code inline="">P.dialog_fields</code> Structure</h2>
<p>The <code inline="">dialog_fields</code> table lets you define interactive UI elements.<br>
Each entry <strong>must be a table</strong> describing one field.</p>
<p>Below are all supported field types:</p>
<hr>
<h3>🏷️ Label</h3>
<blockquote>
<p>Used to display static text.</p>
</blockquote>
<pre><code class="language-lua">{
    type = "label",
    label = "Hello world!"
}
</code></pre>
<hr>
<h3>🔢 Number</h3>
<blockquote>
<p>Used for numeric input, with optional range constraints.<br>
Each number field <strong>must have a unique name</strong>.</p>
</blockquote>
<pre><code class="language-lua">nolimit_number = {
    type = "number",
    label = "Number with no limits",
    value = 47
},

minmax_number = {
    type = "number",
    label = "Min/max range example",
    value = 1,
    range = {
        min = -10,
        max = 10
    }
},
</code></pre>
<hr>
<h3>🎚️ Slider</h3>
<blockquote>
<p>Similar to a number field, but uses a graphical slider.</p>
</blockquote>
<pre><code class="language-lua">slider_number = {
    type = "slider",
    label = "A slider!",
    value = 0.0,
    step = 0.1, -- optional
    range = {   -- optional
        min = -10, -- defaults to 0
        max = 10   -- defaults to 1
    }
},
</code></pre>
<hr>
<h3>📝 Text Edit</h3>
<blockquote>
<p>Allows users to input or edit text.</p>
</blockquote>
<pre><code class="language-lua">textfield = {
    type = "textedit",
    label = "Enter some text here",
    value = "blah blah blah"
},
</code></pre>
<hr>
<h3>✅ Toggle</h3>
<blockquote>
<p>A simple checkbox.</p>
</blockquote>
<pre><code class="language-lua">toggleable = {
    type = "toggle",
    label = "Enable feature",
    value = true
},
</code></pre>
<hr>
<h3>⬇️ Dropdown</h3>
<blockquote>
<p>A dropdown selector with labeled options.</p>
</blockquote>
<pre><code class="language-lua">dropdown_thing = {
    type = "dropdown",
    label = "A dropdown",
    value = 0, -- zero-based index of the current option
    value_labels = { -- required, must have at least one
        "Option A",
        "Option B",
        "Option C"
    }
}
</code></pre>
<hr>
<h3>─ Separator</h3>
<blockquote>
<p>Separators are simply <strong>empty tables</strong> — used to visually space elements.</p>
</blockquote>
<pre><code class="language-lua">{}
</code></pre>
<hr>
<h2>🧰 The <code inline="">andromeda</code> Object</h2>
<p>The global <code inline="">andromeda</code> object provides helper functions, mainly for <strong>playback-related plugins</strong>.</p>

Function | Description
-- | --
andromeda:ticks_to_secs(ticks) | Converts MIDI ticks → seconds (from tick 0).
andromeda:secs_to_ticks(secs) | Converts seconds → MIDI ticks (from time 0).
andromeda:get_ppq() | Returns the project’s PPQ value.
andromeda:get_playhead_tick_pos() | Returns the playhead position in ticks.
andromeda:get_playhead_secs_pos() | Returns the playhead position in seconds.


<hr>
<h3>🧩 Summary</h3>
<ul>
<li>
<p>Plugins live in: <code inline="">/assets/plugins/</code></p>
</li>
<li>
<p>Required fields: <code inline="">plugin_name</code>, <code inline="">plugin_type</code>, and <code inline="">on_apply</code></p>
</li>
<li>
<p>Optional fields: <code inline="">plugin_info</code>, <code inline="">dialog_fields</code></p>
</li>
<li>
<p>Dialog fields build the plugin’s UI dynamically</p>
</li>
<li>
<p>Use the <code inline="">andromeda</code> object for timing and playback utilities</p>
</li>
</ul>
<hr>
</body></html>
</body>
</html>
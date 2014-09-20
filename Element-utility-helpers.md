Badge:
```erb
<%= badge(12, :warning) %> <span class="badge badge-warning">12</span>
```

Label:
```erb
<%= tag_label('Gut!', :success) %> <span class="label label-success">Gut!</span>
```

Glyph (with Glyphicons enabled in bootstrap_overrides):
```erb
<%= glyph(:pencil) %> <i class="icon-pencil"></i>

<%= glyph(:pencil, {:tag => :span}) %> <span class="icon-pencil"></span>
```
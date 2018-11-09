
- Illuminate\Database\
  - Eloquent\Concerns\
    - GuardsAttributes
      - [ ] $unguarded
  - Eloquent\Relations
    - Relations 
      - [x] $constraints 🐶 .  It's changed in only method noConstraints(), and no coroutine jump in the execute process of this method.
      - [x] $morphMap . An array to map class names to their morph names in database.
    - BelongsToMany/HasOneOrMany/HasManyThrough/BelongsTo
      - [ ] $selfJoinCount


- Illuminate\View\Concerns\
  - ManagesLayouts
    - [ ] $parentPlaceholder

- Illuminate\Routing\
  - Route
    - [ ] $validators

- Illuminate\Pagination\
  - AbstractPaginator
    - [ ] currentPathResolver, currentPageResolver, viewFactoryResolver, defaultView, defaultSimpleView
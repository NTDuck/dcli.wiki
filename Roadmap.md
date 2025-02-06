- [ ] Set up basic configurations
  - [ ] Set up build system/package manager/project manager
  - [ ] Set up static analysis toolchain
  - [ ] Set up Docker for containerization
  - [ ] Set up logging (cross-cutting concern, might be paired with AOP/DI framework. Hwo to decouple them?)
  - [ ] Set up basic CI/CD pipeline
  - [ ] Set up preliminary architecture:
    - Architecture: Clean Architecture with deployment level's decoupling
    - Business rules: CRUD operations around a todo-list
    - [x] Complete preliminary domain layer
    - [x] Complete preliminary use cases layer (interactors monolithically coupled with I/O boundaries)
    - [x] Complete infrastructures/dataproviders layer (with in-memory storage)
    - [ ] Complete the rest (MVPC for console GUI, either at infrastructures/adapters or configurations)
    - [ ] Wire everything at configurations layer using a DI framework (teloc/shaku/etc.)
    - [ ] Renovate domain layer using explicit DDD concepts _appropriately_
    - [ ] Renovate use cases layer by decoupling interactors with I/O boundaries
    - [ ] ...
    - [ ] Profiling & optimizations
>
- [ ] Scale horizontally
- [ ] Scale vertically
- [ ] Centralization
- [ ] Delivery Optimizations

Quick todolist:
- Finish smart pointer implementation - provide many concrete wrappers, all usable under same alias
- NewType
- Refactor testing (convention + lib?)
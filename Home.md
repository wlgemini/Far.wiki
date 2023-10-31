## Issues

swift-lang: 

```
1.	Apple Swift version 5.9 (swiftlang-5.9.0.128.108 clang-1500.0.40.1)
2.	Compiling with the current language version
3.	While evaluating request ASTLoweringRequest(Lowering AST to SIL for module FarTests)
4.	While silgen emitFunction SIL function "@$s8FarTests15SettingAPITestsC18dataRequestEchoGetQrvg".
 for getter for dataRequestEchoGet (at /Users/wlgemini/Documents/1.Project/Open/Far/Tests/SettingAPITests.swift:41:9)
Stack dump without symbol names (ensure you have llvm-symbolizer in your PATH or set the environment var `LLVM_SYMBOLIZER_PATH` to point to it):
0  swift-frontend           0x000000010772f14c llvm::sys::PrintStackTrace(llvm::raw_ostream&, int) + 56
1  swift-frontend           0x000000010a2adf2c llvm::sys::RunSignalHandlers() + 112
2  swift-frontend           0x0000000105fef10c SignalHandler(int) + 352
3  libsystem_platform.dylib 0x000000018bb59a24 _sigtramp + 56
4  libsystem_pthread.dylib  0x000000018bb2acc0 pthread_kill + 288
5  libsystem_c.dylib        0x000000018ba3aa50 abort + 180
6  swift-frontend           0x000000010a257374 llvm::vfs::recursive_directory_iterator::increment(std::__1::error_code&) + 0
7  swift-frontend           0x00000001076df890 llvm::report_fatal_error(llvm::Twine const&, bool) + 280
8  swift-frontend           0x00000001076df778 llvm::report_fatal_error(llvm::Twine const&, bool) + 0
9  swift-frontend           0x00000001080795f4 (anonymous namespace)::Transform::transform(swift::Lowering::ManagedValue, swift::Lowering::AbstractionPattern, swift::CanType, swift::Lowering::AbstractionPattern, swift::CanType, swift::SILType, swift::Lowering::SGFContext) (.llvm.8895637422209681515) + 6980
10 swift-frontend           0x000000010628c6e4 swift::Lowering::Conversion::emit(swift::Lowering::SILGenFunction&, swift::SILLocation, swift::Lowering::ManagedValue, swift::Lowering::SGFContext) const + 508
11 swift-frontend           0x0000000107bf4f58 swift::Lowering::ConvertingInitialization::copyOrInitValueInto(swift::Lowering::SILGenFunction&, swift::SILLocation, swift::Lowering::ManagedValue, bool) + 108
12 swift-frontend           0x0000000107936a30 (anonymous namespace)::ScalarResultPlan::finish(swift::Lowering::SILGenFunction&, swift::SILLocation, swift::Lowering::ManagedValue, swift::Lowering::AbstractionPattern, swift::CanType, swift::Lowering::Initialization*, swift::SILFunctionTypeRepresentation) + 396
13 swift-frontend           0x0000000107935ad4 (anonymous namespace)::ScalarResultPlan::finish(swift::Lowering::SILGenFunction&, swift::SILLocation, llvm::ArrayRef<swift::Lowering::ManagedValue>&, swift::SILValue) + 512
14 swift-frontend           0x0000000107a82aec swift::Lowering::SILGenFunction::emitApply(std::__1::unique_ptr<swift::Lowering::ResultPlan, std::__1::default_delete<swift::Lowering::ResultPlan>>&&, swift::Lowering::ArgumentScope&&, swift::SILLocation, swift::Lowering::ManagedValue, swift::SubstitutionMap, llvm::ArrayRef<swift::Lowering::ManagedValue>, swift::Lowering::CalleeTypeInfo const&, swift::OptionSet<swift::ApplyFlags, unsigned char>, swift::Lowering::SGFContext, llvm::Optional<swift::ActorIsolation>) + 2180
15 swift-frontend           0x0000000105117418 (anonymous namespace)::CallEmission::apply(swift::Lowering::SGFContext) + 4248
16 swift-frontend           0x0000000107abd768 swift::Lowering::SILGenFunction::emitGetAccessor(swift::SILLocation, swift::SILDeclRef, swift::SubstitutionMap, swift::Lowering::ArgumentSource&&, bool, bool, swift::Lowering::PreparedArguments&&, swift::Lowering::SGFContext, bool, llvm::Optional<swift::ActorIsolation>) + 796
17 swift-frontend           0x0000000107f377f8 (anonymous namespace)::GetterSetterComponent::get(swift::Lowering::SILGenFunction&, swift::SILLocation, swift::Lowering::ManagedValue, swift::Lowering::SGFContext) && + 284
18 swift-frontend           0x0000000107eae0f4 swift::Lowering::SILGenFunction::emitLoadOfLValue(swift::SILLocation, swift::Lowering::LValue&&, swift::Lowering::SGFContext, bool) + 700
19 swift-frontend           0x0000000107d33e20 (anonymous namespace)::RValueEmitter::visitMemberRefExpr(swift::MemberRefExpr*, swift::Lowering::SGFContext) + 188
20 swift-frontend           0x0000000107ce9174 swift::Lowering::SILGenFunction::emitExprInto(swift::Expr*, swift::Lowering::Initialization*, llvm::Optional<swift::SILLocation>) + 128
21 swift-frontend           0x00000001081796a4 swift::Lowering::SILGenFunction::emitReturnExpr(swift::SILLocation, swift::Expr*) + 1312
22 swift-frontend           0x00000001058cc130 swift::ASTVisitor<(anonymous namespace)::StmtEmitter, void, void, void, void, void, void>::visit(swift::Stmt*) (.llvm.5384354941888427540) + 8520
23 swift-frontend           0x00000001058cb374 swift::ASTVisitor<(anonymous namespace)::StmtEmitter, void, void, void, void, void, void>::visit(swift::Stmt*) (.llvm.5384354941888427540) + 5004
24 swift-frontend           0x0000000107e21864 swift::Lowering::SILGenFunction::emitFunction(swift::FuncDecl*) + 632
25 swift-frontend           0x0000000105104a4c swift::Lowering::SILGenModule::emitFunctionDefinition(swift::SILDeclRef, swift::SILFunction*) + 8004
26 swift-frontend           0x0000000107a1163c emitOrDelayFunction(swift::Lowering::SILGenModule&, swift::SILDeclRef) (.llvm.12369091251732681984) + 168
27 swift-frontend           0x00000001079f8be8 swift::Lowering::SILGenModule::emitFunction(swift::FuncDecl*) + 292
28 swift-frontend           0x00000001081d2260 void llvm::function_ref<void (swift::AccessorDecl*)>::callback_fn<(anonymous namespace)::SILGenType::visitAccessors(swift::AbstractStorageDecl*)::'lambda'(swift::AccessorDecl*)>(long, swift::AccessorDecl*) + 36
29 swift-frontend           0x0000000107c90b70 swift::AbstractStorageDecl::visitExpectedOpaqueAccessors(llvm::function_ref<void (swift::AccessorKind)>) const + 288
30 swift-frontend           0x00000001081d173c (anonymous namespace)::SILGenType::visitAbstractStorageDecl(swift::AbstractStorageDecl*) + 420
31 swift-frontend           0x00000001081ce45c (anonymous namespace)::SILGenType::visitVarDecl(swift::VarDecl*) + 640
32 swift-frontend           0x00000001081c1ba4 (anonymous namespace)::SILGenType::emitType() (.llvm.16014246188637114379) + 212
33 swift-frontend           0x00000001079f6c64 swift::ASTVisitor<swift::Lowering::SILGenModule, void, void, void, void, void, void>::visit(swift::Decl*) + 104
34 swift-frontend           0x0000000107a20608 swift::ASTLoweringRequest::evaluate(swift::Evaluator&, swift::ASTLoweringDescriptor) const + 2908
35 swift-frontend           0x00000001066484fc swift::SimpleRequest<swift::ASTLoweringRequest, std::__1::unique_ptr<swift::SILModule, std::__1::default_delete<swift::SILModule>> (swift::ASTLoweringDescriptor), (swift::RequestFlags)9>::evaluateRequest(swift::ASTLoweringRequest const&, swift::Evaluator&) + 200
36 swift-frontend           0x0000000107a3e948 llvm::Expected<swift::ASTLoweringRequest::OutputType> swift::Evaluator::getResultUncached<swift::ASTLoweringRequest>(swift::ASTLoweringRequest const&) + 584
37 swift-frontend           0x0000000107a223c8 swift::performASTLowering(swift::ModuleDecl*, swift::Lowering::TypeConverter&, swift::SILOptions const&, swift::IRGenOptions const*) + 152
38 swift-frontend           0x000000010a265df8 performCompile(swift::CompilerInstance&, int&, swift::FrontendObserver*) + 2992
39 swift-frontend           0x000000010a269474 swift::performFrontend(llvm::ArrayRef<char const*>, char const*, void*, swift::FrontendObserver*) + 4568
40 swift-frontend           0x0000000109baf4e0 swift::mainEntry(int, char const**) + 4116
41 dyld                     0x000000018b7b1058 start + 2224
Command SwiftEmitModule failed with a nonzero exit code
```
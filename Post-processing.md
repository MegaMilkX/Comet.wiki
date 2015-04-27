    //Get the default render target
    RenderTarget* rt = renderer->GetRenderTarget();
    //Create the post-process object
    PostProcess* pp = renderer->CreatePostProcess();
    //
    rt->SetPostProcess(new PostProcess
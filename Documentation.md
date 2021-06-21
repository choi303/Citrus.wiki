# Inputs
As you can see in the [diagram](https://miro.com/app/board/o9J_lXORBkk=/), input can be found on update function of app class. You can change the inputs to whatever you want just change the char characters on update function.
```c++
  if (keyboard.KeyIsPressed('W'))
	{
		//move forward when pressed W
		gfx.cam3D.AdjustPosition(gfx.cam3D.GetForwardVector() * cameraSpeed * deltaTime);
	}
  //You can change 'W' to 'Up Arrow' button
  if (keyboard.KeyIsPressed(VK_UP)) 
	{
		//move forward when pressed Up Arrow (VK_UP)
		gfx.cam3D.AdjustPosition(gfx.cam3D.GetForwardVector() * cameraSpeed * deltaTime);
        }
```
You can reach all virtual key codes on [microsoft site](https://docs.microsoft.com/en-us/windows/win32/inputdev/virtual-key-codes).
- 'W-A-S-D' for movement
- 'Left Shift' for 2x sprint
- 'F' for for 1.5x sprint
- 'C' for get point light position to camera position
- 'Escape' for quit.

# Graphics
All objects and UI render in [graphics](https://github.com/choi303/Citrus/blob/main/Citrus/Graphics.cpp) class. Also pipeline initialize and adapter reader works in [graphics](https://github.com/choi303/Citrus/blob/main/Citrus/Graphics.cpp) class.
```c++
bool Graphics::SceneGraph()
{
	pContext->OMSetDepthStencilState(pDepthState.Get(), 0);
	pCPU.Frame();
	pPointLight.Draw(cam3D);
	pPointLight.BindCB();
	pObject.Draw(cam3D);
	pSkyBox.Draw(cam3D);
	return true;
}
```
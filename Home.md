一个很轻量级的MVP框架层
## UML
![UML](images/mvp_az_uml.png)
## MVP包中的目录
--model  
&nbsp;|--MostBasicModel  
--presenter  
&nbsp;|--IPresenter  
&nbsp;|--MostBasicPresenter  
--view  
&nbsp;|--IActivity  
&nbsp;|--IView  
&nbsp;|--MostBasicActivity  
&nbsp;|--MostBasicFragment  
--ActivityLifecycleBindCallbacks  
--ApplicationMostBasic  
--FragmentLifecycleBindCallbacks  

核心类只有6个:  
* ApplicationMostBasic  
在ApplicationMostBasic中注册了Activity生命周期的监听,并将其生命周期绑定到对应的presenter.  
当Activity派生至FragmentActivity且实现了IActivity且hasFragment()方法返回true时,会在Activity onCreate时注册Fragment生命周期监听器.  
* ActivityLifecycleBindCallbacks  
Activity生命周期监听器,在其中绑定Activity生命周期至presenter.如果需要还会注册包含的fragment生命周期监听器.  
通过依赖的ApplicationMostBasic对象提供处于活动状态的Activity.  


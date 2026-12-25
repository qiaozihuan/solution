个人认为这是一道思维比较新颖的题目。  
# 解法
## 方格的取法  
显然，一个方格里的两个三明治，肯定是先取掉一个，再靠着斜边把另一个也取掉。  
也就是说，如果我们把取走这个方格里两块三明治的最小代价分别为 $A$ 和 $B$，那么这个格子的答案就是 $\min(A+1, B+1)$。  
接下来就要对每个格子，分别求出它的 $A$ 和 $B$。

## 依赖链

![](https://cdn.luogu.com.cn/upload/image_hosting/my281wnr.png)

假设我们现在想取绿色格子的右上那块。  
它得先依赖另外两块才能被取走。  
而这些被依赖的块自己又有依赖，一直传到边界，就像下图这样：  
![](https://cdn.luogu.com.cn/upload/image_hosting/bv8aaz4u.png)

我们可以写一个 DFS 来模拟这种依赖关系，时间复杂度是 $O(R^2C^2)$，能拿下部分分。

## 简化问题
做竞赛题的时候，如果二维问题太难搞，可以试试先把它**简化成一维**来看。  

这里举一个 $1\times 3$ 的例子：

![](https://cdn.luogu.com.cn/upload/image_hosting/oex6quyr.png)  

在一维的情况下，很容易发现会有一条贯穿整张图的依赖链！

![](https://cdn.luogu.com.cn/upload/image_hosting/mv4ge7q0.png)    

我们手动模拟一下 DFS 的过程：

**青色右上执行 DFS：** 它要求黄色的右上块能被取掉，然后黄色的右上块又要求粉色的右下块能被取掉……  
**黄色右上执行 DFS：** 它也要求粉色的右下块能被取掉……

你看，粉色块被**重复要求了两次**！这里就有优化空间了。

我们可以对每条横着向右的依赖链，从右往左做 DFS，并且每行做完之后不清空 $visit$ 数组（相当于记忆化搜索）。反过来，从左往右的方向也同理。  
这样每行中 DFS 最多把整张图扫一遍，所以总时间复杂度是 $O(RC^2)$。

当然你也可以选择竖链来搞，那样写出来的代码和复杂度会不太一样。下面给的代码里我只用了横链。

无解的判断其实很简单：在访问一个点时，先把它的 $visit$ 状态设成 $-1$（表示正在访问），访问完再改成 $1$。如果在访问过程中又遇到了 $-1$，就说明依赖成环了，这时候把环上的答案都设成 $+\infty$ 就行。

# 程序设计
实现的时候，我们得给一个格子里的两块三明治编个号。我的代码里是按左右来编的：  
![](https://cdn.luogu.com.cn/upload/image_hosting/x4khbxf7.png) 

左边那块记作 $0$，右边那块记作 $1$。

::::success[参考代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
#define rep(i,l,r) for(int i=(l);i<=(r);i++)
#define irep(i,l,r) for(int i=(l);i>=(r);i--)

const int N=409,INF=1e9;
int n,m,ans[N][N];
bool a[N][N];  // true表示'N'型摆放，false表示'Z'型摆放

int tot,vis[N][N];  // tot: 当前DFS中需要取走的三明治总数
                    // vis: 0=未访问，-1=正在访问（用于检测环），1=已访问完成

void reset(){
	memset(vis,0,sizeof(vis));
	tot=0;
}

void dfs(int x,int y,bool half){ // half: 当前要取哪块三明治（0=左/下，1=右/上）
	half=!half; // 关键：必须先取走同格子的另一块三明治
	if(x<1 || x>n || y<1 || y>m || tot>=INF || vis[x][y]==1)return;
	if(vis[x][y]==-1)return tot=INF,void(); // 检测到环，标记为不可行
	vis[x][y]=-1;  // 标记为正在访问
	tot+=2;  // 取走当前格子的两块三明治

	// 水平依赖：根据half决定向左还是向右依赖
	if(half)dfs(x,y+1,0);  // 向右依赖
	else dfs(x,y-1,1);     // 向左依赖

	// 垂直依赖：根据half和当前格子类型决定向上还是向下依赖
	if(half==a[x][y])dfs(x-1,y,!a[x-1][y]);  // 向上依赖
	else dfs(x+1,y,a[x+1][y]);               // 向下依赖
	
	vis[x][y]=1;  // 标记为已访问完成
}

void solve(){
	rep(i,1,n)rep(j,1,m)ans[i][j]=INF;

	rep(i,1,n){
		// 第一遍：从左到右，计算以右半块(half=1)为起点的情况
		reset();
		rep(j,1,m)dfs(i,j,1),ans[i][j]=min(ans[i][j],tot);

		// 第二遍：从右到左，计算以左半块(half=0)为起点的情况
		reset(); 
		irep(j,m,1)dfs(i,j,0),ans[i][j]=min(ans[i][j],tot);
	}

	// 输出结果，INF表示不可行
	rep(i,1,n){
		rep(j,1,m){cout<<(ans[i][j]>=INF?-1:ans[i][j])<<" ";}
		cout<<"\n";
	}
}

signed main(){
	cin>>n>>m;
	rep(i,1,n)rep(j,1,m){
		char c; cin>>c;
		a[i][j]=(c=='N');  // 将字符转换为布尔值
	}
	solve();
}

```
::::

# 总结
遇到多维问题比较复杂的时候，可以试试先降维思考，比如从一维入手，再推广到二维。  

如果发现有些信息被反复计算，就可以从这些重复的地方找优化突破口。

::::info[AI 使用说明]
文章完成后使用 Deepseek 进行少量润色。  
代码使用 Deepseek 打上了注释。
::::

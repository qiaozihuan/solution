一道点分治神题，做完对点分治大人肃然起敬。如果你想用点分治但是看不懂其他题解，可以试试看这篇题解。  
本题解通过了本题目前题解/讨论区所有 Hack 数据，但**不保证不会被其他数据 Hack**，如果您成功 Hack 了我请踹一下我qwq。

## 题意
有一颗 $n$ 个节点的括号树，求树上最长平衡**嵌套**字符串的嵌套数。保证 $1\le n \le 4\times 10^4$。

## 思考
树上路径问题可以考虑点分治解决。首先解决建树问题，考虑把 `(` 看作 $1$，把 `)` 看作 $-1$，那么整棵树就可以转换成点权为正负一的树。

点分治可以子树，所以重点应该是统计经过根的路径的贡献，以下设当前子树重心（也就是根）为 $rt$。

### 路径的贡献
点分治会把子树拆成一条条树链，观察如下的两个链，我们把包含 $rt$ 的链定义为“带根链”，反之则是“非带根链”。一个带根链和一个非带根链可以组成一条完整的字符串。

![](https://cdn.luogu.com.cn/upload/image_hosting/1422w0mm.png)

继续定义“左链”和“右链”分别指这条链最终在左边还是在右边，可以结合上图理解一下，我们先思考线性问题。
::::info[思考1：“两个括号串拼接（结果合法）的最大嵌套数”怎么求？]
左链和右链其实就是两个括号串 $s_1,s_2$。

一个括号串 $s_1$ 的最大嵌套数为**其前缀和 $z_1$ 的最大值**，$s_2$ 同理。  
拼接起来，$s_1$ 的前缀和没有变化，但是 $s_2$ 的前缀和相当于全部加上了 $s_1$ 的总和，即 $z_2\gets sum_{s_1}+z_2$。


我们遍历 $s_1$ 和 $s_2$，求出它们的前缀和最大值 $mxz_1$ 和 $mxz_2$。  
如果你对变量名感到疑惑，可以记住 mn 是 min 的意思、mx 为 max、z 为“正”、d 为“倒”。

最后的结果就是 $\max \{mxz_1,sum_{s_1}+mxz_2\}$。
::::
计算答案比较简单，但是，还有一个问题没有解决，究竟哪些链可以当**合法**左链？哪些可以当**合法**右链？左链和右链拼接后，怎么判断最终字符串**合法**？
::::info[思考2：左链合法，右链合法，最终合法？]
左链 $s_1$ 既然要当左边的那个串，合法的条件就应为任意时刻：$z_1\ge 0$，即 $z_1$ 最小值 $mnz_1\ge 0$。这个式子的意思等价于 $s_1 $ **不出现没有配对的右括号**。

$d_2$ 为 $s_2$ 的后缀和。

右链 $s_2$ 合法的条件就应为任意时刻：$d_2\le 0$，即 $d_2$ 最大值 $mxd_2\le 0$。这个式子的意思等价于 $s_2$ **不出现没有配对的左括号**。

最终合法简单，左右括号数量相等，且没有失配左括号即可：

$sum_{s_1}+sum_{s_2}=0$ 且 $sum_{s_1}+mnz_{s_2}\ge 0$。

::::
大功告成，我们在 `Calc()` 的 `DFS()` 中会拿到很多从根节点到子节点的**带根链**，把它们与队列中的非带根链接起来就行了...吗？

注意**左链在树上是反过来的**！我们要记录的左链的前缀，应该变为后缀，所以还要记录后缀。
::::info[思考3：为了计算贡献，DFS 究竟需要求哪些值？]
$sum$，$mxz$，$mxd$，$mnz$，$mnd$。

求这些东西是非常简单的。
::::
### 拼接
我们用一遍 `DFS()` 求出根到每个点形成的链（包含上述信息），拼接过程如下：
```cpp
//dis[]为链信息，cnt是链数量，pl和pr是存左链队列和右链队列的指针
//dis[] 里的全是带根链，
for(int i=1;i<=cnt;++i)
{
  if(dis[i].dmn>=0)//这条链当左链，队列里的当右链
    for(int j=1;j<=pr;++j);//判断拼接是否合法
  else if(dis[i].dmx<=0)//此链当右链
    for(int j=1;j<=pl;++j);//同上
  if(dis[i].sum==0 && dis[i].zmn>=0)ans=max(ans,dis[i].zmx);//本身合法，计入答案
}
```
### 伪代码
`Calc()` 内部：
- 清空队列和桶（本题不需要桶）。
- 遍历子节点：
  - 对子节点进行 DFS，找到很多链；
  - 将找到的链和队列里的链匹配，统计答案；
  - ~~把找到的链存进队列~~（这是正常点分治的操作，本题不是这样）
  - 再 DFS 一次，找以子节点为根的链，把这些链存入队列。（这是本题特有的操作，为了找无根链）
    
`DFS()` 内部：
- 计算需要的信息。
- 存入找到的链的集合 `dis[]`。
- 继续遍历子节点。
## 实现
总的来说，点分治其实就是找到 $rt$ 后写 `Calc()` 函数计算包含 $rt$ 的路径的贡献。而 `Calc()` 函数内部则是遍历每一个根到子节点的链并保存信息到 $dis$ 数组，接着和队列里的链匹配，贡献答案。

沃已经完全学会点分治啦！

::::error[你可能犯的错误]
- 请确保队列里始终是无根链。
- 请清空队列。
- 注意根到节点的链本身就是合法答案的情况。
- 注意检查判断合法和拼接条件有无写错。
::::
::::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;

const int N=4e4+10;
const int INF=0x3f3f3f3f;
int n,ans,a[N],fa[N];
int sz[N],mxson,all,rt;//找重心
vector<int>vc[N];
struct Node{
	int sum,zmx,zmn,dmx,dmn;
}dis[N],qul[N],qur[N];//找到的链集合，适合当左链的链队列，适合当右链的链队列
bool vis[N];

int cnt,pl,pr;//指针们
inline void DFS(int u,int fa,int sum,int zmx,int zmn,int dmx,int dmn)//计算
{
	sum+=a[u];
	dmx+=a[u];dmx=max(dmx,0);
	dmn+=a[u];zmn=min(zmn,0);
	zmn=min(zmn,sum);
	zmx=max(zmx,sum);
	dis[++cnt]={sum,zmx,zmn,dmx,dmn};
	for(int v:vc[u])
	{
		if(vis[v]||v==fa)continue;
		DFS(v,u,sum,zmx,zmn,dmx,dmn);
	}
}
inline void Calc(int u)
{
	pl=0,pr=0;
	int tmp;
	qul[++pl]={0,0,0,0,0};//注意这里
	qur[++pr]={0,0,0,0,0};
	for(int v:vc[u])
	{
		if(vis[v])continue;
		cnt=0,tmp=max(a[u],0);
		DFS(v,u,a[u],tmp,tmp,tmp,tmp);//找有根链
		for(int i=1;i<=cnt;++i)
		{
			if(dis[i].dmn>=0)//这个链当左链
			{
				for(int j=1;j<=pr;++j)//找队列里的右链
				{
					if(qur[j].sum+dis[i].sum==0 && qur[j].zmn+dis[i].sum>=0)
					{
						ans=max(ans,dis[i].dmx);
						ans=max(ans,dis[i].sum+qur[j].zmx);
					}
				}
			}
			else if(dis[i].dmx<=0)//这个链当右链
			{
				for(int j=1;j<=pl;++j)
				{
					if(qul[j].sum+dis[i].sum==0 && qul[j].sum+dis[i].zmn>=0)
					{
						ans=max(ans,qul[j].dmx);
						ans=max(ans,qul[j].sum+dis[i].zmx);
					}
				}	
			}
			if(dis[i].sum==0 && dis[i].zmn>=0)ans=max(ans,dis[i].zmx);//本身就是答案
		}
		cnt=0;
		DFS(v,u,0,0,0,0,0);//找无根链，为了存进队列
		for(int i=1;i<=cnt;++i)
		{
			if(dis[i].dmn>=0)qul[++pl]=dis[i];
			if(dis[i].dmx<=0)qur[++pr]=dis[i];
		}
	}
} 
inline void Getrt(int u,int fa)
{
	sz[u]=1;
    int son=0;
	for(int v:vc[u])
	{
		if(v==fa||vis[v])continue;
		Getrt(v,u);
		sz[u]+=sz[v];
		son=max(son,sz[v]); 
	}
	son=max(son,all-sz[u]);
	if(son<mxson)mxson=son,rt=u; 
}
inline void Devide(int u)//点分治主函数
{
    vis[u]=1,Calc(u);
    for(int v:vc[u])
    {
        if(vis[v])continue;
        mxson=all=sz[v];
        Getrt(v,0),Devide(rt);
    }
}

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>n;
	for(int i=2;i<=n;++i)
	{
		cin>>fa[i];
		vc[fa[i]].push_back(i);
		vc[i].push_back(fa[i]);
	}
	for(int i=1;i<=n;++i)
	{
		char x;cin>>x;
		a[i]=(x=='('?1:-1);
	}
	all=mxson=n;
	Getrt(1,0);
	Devide(rt);
	cout<<ans<<'\n';
	return 0;
}
```

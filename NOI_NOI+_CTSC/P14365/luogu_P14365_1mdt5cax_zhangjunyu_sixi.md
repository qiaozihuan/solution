## **前置知识**
-   **树链剖分**：会打板子就行。
   
-   **珂朵莉树**：会打板子且对指针稍有理解即可。
   
-   **权值树状数组**：~~（想必来做这题的 dalao 应该都会）~~。


## **正文**

**前言**：本题所考察的知识点都没有挖的很深，只是要求应用稍微灵活一点就行。~~（因为本蒟蒻就是打完树剖板子就来的这题）~~。

 ### **数据处理**

 **离散化**：可以观察到，本题所给出的活力值 $c$ 仅存在比较大小的作用，因此可直接离散化限制其值域，方便后续树状数组的使用。

 **建树**：本题题意描述里的树是被一条条边逐渐建成的，但分析一下可知，由于他保证每次让我们查询的点此时一定已被建出，因此可以直接先把整棵树建出，然后对其进行**重链剖分**，分出来的链上存储每个点离散化后的活力值。
 

### **解题过程**

现在开始考虑本题需要维护的东西，很显然，每次建路的成本就是 **$1$ 号城市到 $A$ 号城市上的简单路径的逆序对的个数**。

不过这个东西线段树似乎并不太好维护，尤其还是在剖分出来的链上。

同时考虑到本题存在区间推平操作，~~（也因为珂朵莉很可爱）~~，因此选用**珂朵莉树**对链进行维护。

理清楚这些东西后，后面的难点就在于处理逆序对了，利用树链剖分的性质，我们可以快速确定出每一次查询路径所对应的所有区间，但这些区间在链上并不一定是连续的，好像求不了逆序对？

别慌，虽然区间看似是乱的，但本题中我们查询的路径均为从 $1$ 号城市到指定的 $A$ 号城市，而 $1$ 号城市又是整棵树的根节点，其深度也是整棵树上最小的。

所以，我们在利用树剖找出这条路时，**遍历到的顺序也正好是此路的倒序**（即从 $A$ 到 $1$ 的路径）此时我们只需要再单开一个类似队列的东西，**倒序存储**我们访问到的每个区间段，存下每一段对应的活力值以及其出现的个数。

把每次询问的所有区间段存好后就正常开个权值树状数组快速求逆序对的个数输出即可。

其他一些细节都写注释里了，完整代码在此附上。

```cpp
#include <bits/stdc++.h>
using namespace std;
#define IT set<node>::iterator

inline void read(int &a)
{
	int s=0;
	char ch=getchar();
	while (ch >= '0' and ch <= '9')
	{
		s=(s<<3)+(s<<1)+(ch^48);
		ch=getchar();
	}
	a=s;
}
inline void write(int x)
{
	if (x > 9)
	{
		write(x/10);
	}
	putchar(x%10+'0');
	return;
}
int c[100005],a[100005],b[100005];
vector <int> tu[100005];
//树剖经典 
int fa[100005],dep[100005],son[100005],size[100005];
int cnt=0;
int top[100005],dfn[100005],lian[100005];
int san[100005],js=0,n;//离散化用 
int trz[100005];//这个是树状数组的 
//树剖板子 
inline void dfs(int k,int d,int f)
{
	fa[k]=f;
	dep[k]=d;
	size[k]=0;
	int fz=cnt;
	cnt++;
	for (register int i = 0;i < tu[k].size();i++)
	{
		if (tu[k][i] == f)
		{
			continue;
		}
		dfs(tu[k][i],d+1,k);
	}
	size[k]+=cnt-fz;
	for (register int i = 0;i < tu[k].size();i++)
	{
		if (tu[k][i] == fa[k])
		{
			continue;
		}
		if (size[tu[k][i]] > size[son[k]])
		{
			son[k]=tu[k][i];
		}
	}
	return;
}
inline void dfs2(int k,int ftop)
{
	cnt++;
	top[k]=ftop;
	dfn[k]=cnt;
	lian[cnt]=c[k];
	if (son[k])
	{
		dfs2(son[k],ftop);
	}
	for (register int i = 0;i < tu[k].size();i++)
	{
		if (tu[k][i] == fa[k] or tu[k][i] == son[k])
		{
			continue;
		}
		dfs2(tu[k][i],tu[k][i]);
	}
	return;
}
//------------ 

//权值树状数组相关函数 
inline void add(int x,int v)
{
	int fz=x;
	while (fz <= n)
	{
		trz[fz]+=v;
		//fz+=lowbit(fz);
		fz+=(fz)&(-fz);
	}
	return;
}
inline int cha(int x)
{
	x--;
	int sum=0;
	while (x >= 1)
	{
		sum+=trz[x];
		//x-=lowbit(x);
		x-=(x)&(-x);
	}
	return sum;
}
//------------- 

//整合区间段用 
struct fd
{
	int cnt,v;
	//v是区间段对应的活力值 
	//cnt是表示此段内有多少个v 
};
fd du[100005];
int fr=100000,fl=100001;
//----------------

//可爱的珂朵莉 
struct node
{
	int l,r;
	mutable int v;
	node(int L,int R=-1,int V=0):l(L),r(R),v(V){}
	bool friend operator<(node a,node b)
	{
		return a.l < b.l;
	}
};
set <node> tree;
IT cut(int pos)//分割 
{
	IT it=tree.lower_bound(node(pos));
	if (it != tree.end() and it->l == pos)
	{
		return it;
	}
	it--;
	int l=it->l,r=it->r,v=it->v;
	tree.erase(it);
	tree.insert(node(l,pos-1,v));
	return tree.insert(node(pos,r,v)).first;
}
inline void gai(int x,int y,int v)//推平 
{
	while (top[x] != top[y])
	{
		IT itr=cut(dfn[y]+1),itl=cut(dfn[top[y]]);
		itr--;
		int l=itl->l,r=itr->r;
		itr++;
		tree.erase(itl,itr);
		tree.insert(node(l,r,v));
		y=fa[top[y]];
	}
	IT itr=cut(dfn[y]+1),itl=cut(dfn[top[y]]);
	itr--;
	//注意这里获取的右端点是需要的区间 ，因此要先减一得到右端点所在区间的指针 
	int l=itl->l,r=itr->r;
	itr++;
	tree.erase(itl,itr);
	tree.insert(node(l,r,v));
	return;
}
//--------------

 
inline int ask(int x,int y)
{
	fl=100001,fr=100000;
	while (top[x] != top[y])
	{
		IT itr=cut(dfn[y]+1),itl=cut(dfn[top[y]]);
		itr--;
		if (itl != tree.begin())
		{
			itl--;
			for (;itr != itl;itr--)
			{
				//注意倒叙存储 
				fl--;
				du[fl]={itr->r-itr->l+1,itr->v};
			}
		}
		else
		{
			for (;itr != itl;itr--)
			{
				fl--;
				du[fl]={itr->r-itr->l+1,itr->v};
			}
			fl--;
			du[fl]={itl->r-itl->l+1,itl->v};
		}
		y=fa[top[y]];
	}
	IT itr=cut(dfn[y]+1),itl=cut(dfn[top[y]]);
		itr--;
		if (itl != tree.begin())
		{
			itl--;
			for (;itr != itl;itr--)
			{
				fl--;
				du[fl]={itr->r-itr->l+1,itr->v};
			}
		}
		else
		{
			for (;itr != itl;itr--)
			{
				fl--;
				du[fl]={itr->r-itr->l+1,itr->v};
			}
			fl--;
			du[fl]={itl->r-itl->l+1,itl->v};
		}
		int sum=0;
	for (register int i = fr;i >= fl;i--)
	{
		sum+=cha(du[i].v)*du[i].cnt;
		add(du[i].v,du[i].cnt);
	}
	//回溯式清空，不然 T飞了 
	for (register int i = fr;i >= fl;i--)
	{
		add(du[i].v,-1*du[i].cnt);
	}
	return sum;
}
int main()
{
	read(n);
	for (register int i = 1;i <= n;i++)
	{
		read(c[i]);
		san[++js]=c[i];
	}
	sort(san+1,san+1+n);
	int cntt=unique(san+1,san+1+n)-san-1;
	//一定不要跟全局变量重名！！！ 
	for (register int i = 1;i <= n;i++)
	{
		c[i]=lower_bound(san+1,san+1+cntt,c[i])-san;
	}
	for (register int i = 1;i < n;i++)//建树 
	{
		read(a[i]),read(b[i]);
		tu[a[i]].push_back(b[i]);
		tu[b[i]].push_back(a[i]);
	}
	dfs(1,1,0);
	cnt=0;
	dfs2(1,1);
	for (register int i = 1;i <= n;i++)
	{
		tree.insert(node(i,i,lian[i]));
	}
	for (register int i = 1;i < n;i++)//注意是小于n，本人卡了 10几分钟。。。 
	{
		write(ask(1,a[i]));
		putchar('\n');
		gai(1,a[i],c[b[i]]);
	}
	return 0;
 } 
```


说句闲话，~~话说应该没人跟我一样为了打这题的珂朵莉树而去学的树剖吧~~。

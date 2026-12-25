考虑对于每一个操作单元，它只能走到结束位置向下的节点，因此我们可以考虑分离每一次操作单元。由于前面所说的移动性质，我们必须要让机器人在某次复读操作到达 $u$ 之前把 $u$ 以上的所有宝藏挖出来。

对于每一个操作单元，我们可以把它们的起点合并，组合成一棵新树。对于这棵新树，我们需要从原根节点开始，到在原树中最后一次复读操作之后停止的节点结束，这些步骤需要一次指令完成。

考虑这一次指令的长度。除了停止节点到根节点的路径只走了一次以外，其余的每一条路径都走了两遍，因此总长度为 $(siz_2-1)\times 2-dep_2$。

对于每种指令，暴力枚举截止位置即可。

二叉树题写代码时注意不要把左右儿子搞混了！

代码如下：

```cpp
#include <bits/stdc++.h>
using namespace std;
#define int long long

const int maxn=2005; 
int siz1,siz2,p1,p2,ans=0x3f3f3f;

struct node{int ls,rs;}t1[maxn],t2[maxn]/*原、新*/;

int input()
{
	int tmp=getchar()-'0',gg=++siz1;
	if(tmp==1||tmp==3) t1[gg].ls=input();
	if(tmp==2||tmp==3) t1[gg].rs=input();
	// cout<<gg<<endl;
	return gg;
}

void dfs(int p,int q)
{
	if(p==p1||q==p2) p2=q,q=1;
	if(t1[p].ls)
	{
		if(!t2[q].ls) t2[q].ls=++siz2;
		// cout<<siz2<<"qwq"<<endl;
		dfs(t1[p].ls,t2[q].ls);
	}
	if(t1[p].rs)
	{
		if(!t2[q].rs) t2[q].rs=++siz2;
		// cout<<siz2<<"qwq"<<endl;
		dfs(t1[p].rs,t2[q].rs);
	}
}

void calc(int u,int dep)
{
	p1=u,p2=0,siz2=1;
	memset(t2,0,sizeof t2);
	dfs(1,siz2);
	ans=min(ans,(siz2-1)*2-dep);
	// cout<<ans<<endl;
	if(t1[u].ls) calc(t1[u].ls,dep+1);
	if(t1[u].rs) calc(t1[u].rs,dep+1);
}

signed main()
{
	input();
	calc(1,0);
	cout<<ans;
	return 0;
}
```

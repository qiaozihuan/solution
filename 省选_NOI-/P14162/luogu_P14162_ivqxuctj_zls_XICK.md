## Preface

模拟赛挂了，写篇题解。

警钟长鸣：

- 多测清空要清干净。

- 数组别开小。

不然你就会像蒟蒻笔者一样 $100pts \to 0pts$。

## Analysis

观察部分分有个很显眼的提示，$i-a_i$、$i+a_i$ 其实就是题目绝对值柿子去掉绝对值的结果。

简单想一下，由于 $i$、$j$ 不同，$i+a_i=j+a_j$、$i-a_i=j-a_j$ 不可能同时成立。

可以写一个 $O(n^2)$ 的暴力，去硬性地连边、判匹配。

考虑优化，直接连边再判断很浪费我们维护的 $i+a_i$、$i-a_i$，我们把这些东西离散化之后可以得到 $2n$ 个点，有什么用呢 emmm。

我们把 $i+a_i$、$i-a_i$ 离散化后记为 $L_i$、$R_i$，在它们之间连一条边（边顺便存原来的编号，便于后续输出方案），我们得到了类似二分图的东西，这时候如果我们要使匹配成立，**每一个强连通分量有偶数个点**，这个是显然的，否则会有落单的。

但是直接维护强连通分量复杂度还是很大的，我们对应到这个“二分图”上，如果一个 $R_i$ 入度为奇数，意味着原来**有一个数不能通过 $R_i$ 匹配**（其他的两两匹配），要绕去其它地方。

而**如果 $R_i$ 入度奇数的 $i$ 有奇数个**（$L_i$ 也行，判一个即可），那么肯定会漏一个，这时输出 `No`；

那么除了这种情况都合法吗？理性地手推一下，这是个强连通分量，如果剩下的是偶数个，那么必然可以通过一定的置换，把他们归并到一个 $L_i$ 或 $R_i$ 上。

上面这一部分维护一个入度 $d_i$ 就行，其它的匹配我们用 DFS 跑一遍存起来。

接下来是比较困难的输出匹配，但其实实现方案很多，这里提供一种：

前面提到，有一些边需要一定的置换才能归到一个 $L_i$ 或 $R_i$ 上，我们可以在 DFS 的时候顺便维护点的邻点（或者视为其父结点），对于每一个 $R_i$ 入度为奇数的点，存起来，如果它有邻点，改变其邻点的空闲与否，并打上标记。

为了防止重复置换，我们还可以在 DFS 的时候存储点的 DFS 序（怎么要这么多东西 qwq），倒序扫每个点。

具体的实现片段：

```cpp
for(int i=cnt;i;i--){
	int x=df[i];
	if(now[x]&&fa[x]!=-1){
		int id=root[x];//对应的原来的数
		vis[id]=1;//标记
		now[fa[x]]^=1;//异或恰好是 0/1 互换
	}
}
```

然后，被标记的我们把它归到 $L_i$，没被标记的（原来就匹配的）归到 $R_i$。

最后枚举 $L_i$、$R_i$ 两两输出对应的边就做完了。

## Details

多测需要清空的有：

```
cnt=0;//DFS 序下标
l=0;r=0;//离散化 L[i]、R[i] 下标
t=0;//边下标
memset(vis,0,sizeof vis);//标记
memset(h,0,sizeof h);//链式前向星的 head 数组
memset(now,0,sizeof now);//R[i] 为奇数时未处理的边
memset(fa,-1,sizeof fa);//邻结点
memset(d,0,sizeof d);//入度
memset(b,0,sizeof b);//DFS 的标记数组
```

如此庞大。

存边时：

```cpp
for(int i=1;i<=n;i++){
	if(vis[i]){
		lft[L[i]-1].push_back(i);
	}
	else rgt[R[i]-1].push_back(i);
}
//vector 最好使用 0-based
```

输出时：

```cpp
for(int u=0;u<l;u++){
		for(int j=0;j<(int)lft[u].size()-1;j+=2){
			//...
      //vector 的 size 是无符号整型，记得强制转
		}
	}
```

## AC Code

```cpp
#include <bits/stdc++.h>
#define zls rp++
#define ll long long
using namespace std;
const ll inf=1e9;
int n;
struct node{
	int id;
	ll w,pl,pr;
}p[100005];
map<ll,int>mpl,mpr;
int L[100005],R[100005],d[200005];
struct edge{
	int to,nx,rt;
}g[200005];
int h[200005],t=0,b[200005],fa[200005];
void add(int u,int v,int rt){
	g[++t].to=v;
	g[t].nx=h[u];
	g[t].rt=rt;
	h[u]=t;
}
int l=0,r=0;
int cnt=0,df[200005],flag=0;
int root[200005],now[200005];
int vis[200005],m;
void work(){
	cnt=0;l=0;r=0;flag=0;t=0;
	memset(vis,0,sizeof vis);
	memset(h,0,sizeof h);
	memset(root,-1,sizeof root);
	memset(now,0,sizeof now);
	memset(fa,-1,sizeof fa);
	memset(d,0,sizeof d);
	memset(b,0,sizeof b);
	mpl.clear();mpr.clear();
	cin>>n;
	for(int i=1;i<=n;i++){
		cin>>p[i].w;
		p[i].id=i;
		p[i].pl=i+p[i].w;
		p[i].pr=p[i].w-i;
		if(!mpl.count(p[i].pl))mpl[p[i].pl]=++l;
		if(!mpr.count(p[i].pr))mpr[p[i].pr]=++r;
		L[i]=mpl[p[i].pl];R[i]=mpr[p[i].pr];//离散化 
	}
	if(n==2){
		if(abs(p[1].w-p[2].w)==1){
			cout<<"Yes\n";
			cout<<"1 2\n";
		}
		else cout<<"No\n";
		return ;
	}
	for(int i=1;i<=n;i++){
		int x=L[i],y=R[i]+l;//二分偏移
		add(x,y,i);add(y,x,i);
		d[x]++;d[y]++;
	}
	m=l+r;
	for(int s=1;s<=m;s++){
		if(b[s])continue;
		b[s]=1;fa[s]=-1;
		flag=0;
		stack<int>st;
		st.push(s);
		while(!st.empty()){
			int x=st.top();
			st.pop();
			df[++cnt]=x;
			if(x>l&&(d[x]&1))flag++;
			for(int i=h[x];i;i=g[i].nx){
				int v=g[i].to;
				if(!b[v]){
					b[v]=1;
					fa[v]=x;
					root[v]=g[i].rt;
					st.push(v);
				}
			}
		}
		if(flag&1){
			cout<<"No\n";
			return ;
		}
	}
	vector<vector<int> >lft(l),rgt(r);
	for(int i=l+1;i<=m;i++){
		if(d[i]&1)now[i]=1;
	}
	for(int i=cnt;i;i--){
		int x=df[i];
		if(now[x]&&fa[x]!=-1){
			int id=root[x];
			vis[id]=1;
			now[fa[x]]^=1;
		}
	}
	for(int i=1;i<=n;i++){
		if(vis[i]){
			lft[L[i]-1].push_back(i);
		}
		else rgt[R[i]-1].push_back(i);
	}
	cout<<"Yes\n";
	for(int u=0;u<l;u++){
		for(int j=0;j<(int)lft[u].size()-1;j+=2){
			cout<<lft[u][j]<<" "<<lft[u][j+1]<<"\n";
		}
	}
	for(int u=0;u<r;u++){
		for(int j=0;j<(int)rgt[u].size()-1;j+=2){
			cout<<rgt[u][j]<<" "<<rgt[u][j+1]<<"\n";
		}
	}
}
int main(){
	ios::sync_with_stdio(false);
	cin.tie(0);
	cout.tie(0);
	int T;
	cin>>T;
	while(T--)work();
	return 0;
}

```

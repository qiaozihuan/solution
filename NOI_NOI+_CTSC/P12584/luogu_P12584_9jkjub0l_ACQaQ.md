Update on 29&30/9/2026：修正了一点代码小错误（$c_i$ 大于 $0$ 时均可加入计算类型一的边的第 $2$ 种计算方式），感谢 @[CuteLord](https://www.luogu.com.cn/user/1114894) 的贡献。

蒟蒻的第一篇紫题题解。参考我们学校初二简单 [ReynardT](https://www.luogu.com.cn/user/256068) 老师的做法。

可以将所有十字路口和道路简化成一个无向图，则有两种边：

- $x \rightarrow x+1\ (1 \le x < n)$
- $a_i \rightarrow b_i\ (1 \le i \le m)$

我们称第一种边为类型一的边，第二种为类型二的边。

其中你可以将两条边上的边权设为 $1$，其余为 $0$。令 $d(l,r)$ 表示从点 $l$ 到点 $r$的最短路径值，最大化 $R = \sum_{l=1}^{n} \sum_{r=1}^{n} d(l,r)$。

设将一条边的边权改为 $1$ 的操作视为将该边删除。在不考虑第二种边的情况下，可得删除一条类型一的边对答案的贡献 $V(x) = 2x(n-x)$，即所有 $[1,x]$ 为起点 $[x+1,n]$ 为终点的路径或和所有 $[x+1,n]$ 为起点 $[1,x]$ 为终点的路径的数量和，因为这些路径都必须包括这条边，如下图所示。

![](https://cdn.luogu.com.cn/upload/image_hosting/5z2v597q.png)

定义 $S(x)$ 表示所有跨越点 $x$ 的 $a_i \rightarrow b_i$ 类型边的集合，即所有满足 $a_i \le x < b_i$ 的边类型二边的集合。

现在可以盲猜一个结论：删除的边中至少有一条为类型一的边。证明为如果只删类型二的边，这 $n$ 个节点还可以通过类型一的边连通起来，对答案起不到任何作用。所以，我们可以得出要不删除一条类型一的边和一条类型二的边，要不删的都是第一类型的边。

现在对删边的类型进行分类讨论：

:::info[删除两条类型一的边]{open}

这种删边方法有两种情况。

- 可以删除两条满足 $S(i) = S(j) = \emptyset\ (i < j < n)$ 的边，即这两条边均为桥。删除后整个图会变成如下所示的三个连通块 $[1,i],[i+1,j]$ 和 $[j+1,n]$，答案 $R = V(i)+(j)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/czymvg9j.png)

- 也可以删除两条满足 $S(i) = S(j) \ne \emptyset\ (i<j<n)$ 的边，即跨越这两条边的类型二的边的集合相同。删除后会变成如下图所示两个连通块 $[1,i],[j+1,n]$ 和 $[i+1,j]$（由于有新边连接 $[1,i]$ 和 $[j+1,n]$，所以这两个区域为一个连通块），答案 $R = V(j-i)$。**注意只要 $c_i > 0$ 都必须计算此贡献。否则会被 Hack。

![](https://cdn.luogu.com.cn/upload/image_hosting/v0m1ur18.png)

:::

:::info[删除一条类型一的边和一条类型二的边]{open}

这种删边方法只有一种情况。

删除一条 $|S(i)|=1$ 的类型一的边以及唯一跨越它的类型二的边，如果采用本方法删除，则会将整个图划分为两个如下图所示连通块 $[1,i]$ 和 $[i+1,n]$，答案 $R = V(i)$。

![](https://cdn.luogu.com.cn/upload/image_hosting/d3kc2rgv.png)

:::

显然的，除第二种删边方案需要判断 $S(i) = S(j)$ 之外，其他两种方案均只需简单记录其 $S(i)$ 的大小即可。我们可以使用异或哈希进行判断，对每一条类型二的边随机一个权值，再通过异或差分求出每条类型一的边的 $S(i)$ 的权值，即可判断是否 $S(i) = S(j)$。接下来将所有权值相同的类型一的边一起处理，二分找到使得对于每条边和他匹配最优秀的一条边。设即找到 $k$ 使得边 $j$ 和 $k$ 产生的答案 $R = V(k-j)$ 最大。

通过分析，二次函数 $V(x) = 2x(n-x)$ 的最大值在 $x = \frac{n}{2}$ 上，所以使用二分查找寻找使得 $k-j$ 最接近 $\frac{n}{2}$ 即可。

时间复杂度约为 $O(n \log_2n)$。

```cpp
#include<bits/stdc++.h>
#define ll long long
#define ull unsigned long long
using namespace std;
const int N=5e5+5;
struct edge{
	int a,b;
}a[N];
struct node{
	int id;
	ull val;
}b[N];
ull h[N];
int c[N],br[N],tmp[N];
int n,m;
mt19937_64 rng(chrono::steady_clock::now().time_since_epoch().count());
ll calc(ll x){
	return 2*x*(n-x);
}
bool cmp(int x,int y){
	return calc(x)>calc(y);
}
bool cmp2(node x,node y){
	return x.val<y.val;
}
long long findEdges(int N,vector<int> A,vector<int> B){
	n=N;m=A.size();
	for(int i=0;i<m;i++) a[i+1]={min(A[i],B[i]),max(A[i],B[i])};
	for(int i=1;i<=m;i++){
		ull x=rng();
		c[a[i].a]++;c[a[i].b]--;
		h[a[i].a]^=x;h[a[i].b]^=x;
	}
	int k=0,k1=0;ll ans=0;
	for(int i=1;i<n;i++){
		c[i]+=c[i-1];
		h[i]^=h[i-1];
		if(c[i]==0) br[++k]=i;
		else if(c[i]==1) ans=max(ans,calc(i));
		b[++k1]={i,h[i]};
	}
	if(k>=2){
		sort(br+1,br+k+1,cmp);
		ans=max(ans,calc(br[1])+calc(br[2]));
	}
	if(k1<=1) return ans;
	sort(b+1,b+k1+1,cmp2);
	for(int i=1;i<=k1;i++){
		if(b[i].val!=b[i-1].val){
			int j=i,t=0;
			tmp[++t]=b[j++].id;
			while(b[j].val==b[j-1].val) tmp[++t]=b[j++].id;
			if(t<=1) continue;
			sort(tmp+1,tmp+t+1);
			for(int l=1;l<=t;l++){
				int p=lower_bound(tmp+1,tmp+t+1,tmp[l]+n/2)-tmp;
				if(p<=t) ans=max(ans,calc(tmp[p]-tmp[l]));
				if(p>1&&tmp[p-1]>tmp[l]) ans=max(ans,calc(tmp[p-1]-tmp[l]));  
			}
		}
	}
	return ans;
} 
// void solve(){
// 	vector<int> a(N,0),b(N,0);
// 	int n,m;
// 	cin>>n>>m;
// 	for(int i=0;i<m;i++) cin>>a[i]>>b[i];
// 	cout<<findEdges(n,a,b);
// }
// signed main(){
// 	ios::sync_with_stdio(0);
// 	cin.tie(0);cout.tie(0);
// 	int T=1;
// 	while(T--) solve();
// 	return 0;
// }
```

本篇题解可能会有各种语言漏洞或逻辑错误，欢迎大佬们指出并帮忙修改。也可以写一篇题解进行补充。

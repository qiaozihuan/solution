tea why bee bee s 找到的计数，大家要共同欣赏！


先有一个朴素的 dp：设 $g_{l,r}$ 为生成 $P$ 序列的区间 $[l,r]$ 的方案数。区间 $[l,r]$ 是合法的当且仅当 $P_{[l,r]}$ 形成一个值域连续段。转移则枚举此区间内第一次的分割点。


考虑特殊性质 $P_i=i$，注意到每个长度相同的合法区间是本质相同的，所以可以压缩状态。设 $f_i$ 为长度为 $i$ 的区间的答案，有转移 $f_i=\sum_{j=1}^{i-1}f_jf_{i-j}$。这是经典的卡特兰数形式，则 $f_{i}=\frac{\binom{2(i-1)}{i-1}}{i}$。


考虑拓展如上做法。对于如下的例子：$2,1,4,3,6,5,8,7\dots $，有若干种分割方案：$2,1|4,3|6,5|8,7\dots $。令这些分割点为 $p_1,p_2\dots p_k$，令 $p_0=0,p_{k+1}=n$。注意到接下来的合法区间一定是某个 $(p_{i},p_j]$ 或 $(p_i,p_{i+1}]$ 的子区间，而这个结论容易反证得出。


因此如果能描述出进入这些 $(p_{i},p_{i+1}]$ 区间之前的方案数，我们就可以将区间划分为若干不交子区间然后递归，复杂度不会超过 $O(n^2)$。根据特殊性质有显然的转移：

$$g_{[l,r]}=f_{k+1}\prod_{t=0}^{k}g_{[p_t+1,p_{t+1}]}$$。


因为整个过程中的分割点的总数是 $O(n)$ 的，所以只要我们能快速找到一个区间的分割点就可以将复杂度降下来。这里存在 $O(n\log n)$ 的主席树做法，但因为时空常数巨大而无法通过 $5\times 10^5$ 的数据，因此暂不解说。


以下是一个简单的 $O(n)$ 做法，由机房大神得出：


先得到任意一个合法的方案，这个结构形如一棵二叉树。根据一个点所代表的区间 $[l,r]$ 是否有 $[P_l>P_r]$ 可以将点化为两类。


![](https://cdn.luogu.com.cn/upload/image_hosting/rke9nh10.png)


在 DFS 过程中将同类点从下到上进行合并：

![](https://cdn.luogu.com.cn/upload/image_hosting/oq8kllyw.png)

此时答案即 $\prod_{u}f_{son_u}$，其中 $son_u$ 为  $u$ 的儿子个数。


初始方案可以通过栈合并相邻的值域连续段来得到。

本题 $O(n^2)$ 做法是有趣而并不困难的，但 $O(n)$ 做法就比较人类智慧。


当然如果你会析合树这种神秘科技，那你肯定直接秒了此题。不过这棵析合树是不存在析点的，所以才有以上做法。

代码：

```cpp
#include<bits/stdc++.h>
using namespace std;
using ll=long long;
const int N=1e6+5,P=998244353;
inline ll ksm(ll a,int b){
	ll res=1;
	while(b){
		if(b&1)res=res*a%P;
		a=a*a%P,b>>=1;
	}
	return res;
}
ll fac[N],inv[N];
ll Cat[N],ans=1;
int n,p[N];
inline ll C(int n,int m){return (m<0||n<m)?0ll:fac[n]*inv[m]%P*inv[n-m]%P;}
struct node{
	int l,r,id;
}st[N];
int top;
int cnt;
int of[N][2],tcn[N],fa[N];
bool dir[N];
int son[N];
inline void add(int x,int y){of[x][tcn[x]++]=y;fa[y]=x;}
void dfs(int u){
	if(u<=n)return ;
	son[u]=2;
	dfs(of[u][0]),dfs(of[u][1]);
	if(fa[u]&&dir[fa[u]]==dir[u])son[fa[u]]+=son[u]-1,son[u]=0;
}
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n;
	cnt=n;
	for(int i=1;i<=n;i++)cin>>p[i];
	int up=n<<1;
	fac[0]=inv[0]=1;
	for(int i=1;i<=up;i++)fac[i]=fac[i-1]*i%P;
	inv[up]=ksm(fac[up],P-2);
	for(int i=up-1;i>=1;i--)inv[i]=inv[i+1]*(i+1)%P;
	Cat[0]=1;
	for(int i=1;i<=n;i++)Cat[i]=(C(2*i-2,i-1)-C(2*i-2,i-2)+P)%P;
	for(int i=1;i<=n;i++){
		st[++top]={p[i],p[i],i};
		while(top>1){
			bool fl=st[top-1].l>st[top].l;
			if(st[top].l==st[top-1].r+1)st[top-1].r=st[top].r;
			else if(st[top].r==st[top-1].l-1)st[top-1].l=st[top].l;
			else break;
			++cnt;
			dir[cnt]=fl;
			add(cnt,st[top-1].id),add(cnt,st[top].id);
			top--;
			st[top].id=cnt;
		}
	}
	if(top!=1){
		cout<<"0\n";
		return 0;
	}
	dfs(cnt);
	for(int i=1;i<=cnt;i++)ans=ans*Cat[son[i]]%P;
	cout<<ans<<"\n";
	return 0;
}
```

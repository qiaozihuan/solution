好题，但是卡常不好玩。

因为 $x$ 是定值，先将所有 $b_i$ 减去 $x$，接下来的 $b_i$ 指减去 $x$ 后的 $b_i$。询问转化为求 $\sum\limits_{i=l}^r[(\max\limits_{j=l}^ia_j)\mid b_i]$。接下来题解中的 $x$ 将有别的含义。

显然，$\max\limits_{j=l}^ia_j$ 的可以被分割为若干个取值相等的连续段。开始时先预处理出对于每个 $a_i$，其左边最靠左且**小于等于**它的位置，记为 $x_i$；以及其右边最靠右且**严格小于**它的位置，记为 $y_i$。使用单调栈容易求出。那么只要 $x_i\le l$，那么连续段 $[i,y_i]$ 就可以对这次询问产生贡献，对应的 $a_j$ 均为 $a_i$，$y_i$ 为**严格小于**它的位置是为了防止算重。询问转化为求 $\sum\limits_{i=l}^r([x_i\le l]\sum\limits_{j=i}^{\min\{r,y_i\}}[a_i\mid b_j])$。

我们观察 $\min\{r,y_i\}$，什么时候这个值为 $r$ 呢？显然满足这个需要 $x_i\le l\le i\le r\le y_i$，既然 $[x_i,y_i]$ 覆盖了整个区间 $[l,r]$，说明 $a_i$ 为区间 $[l,r]$ 中的最大值，且在所有最大值中最靠右。这个位置是只有 $1$ 个的，使用线段树维护，找到这个位置即可，记为位置 $u$。询问转化为求 $\sum\limits_{i=l}^r([x_i\le l]\sum\limits_{j=i}^{y_i}[a_i\mid b_j])-\sum\limits_{j=r+1}^{y_u}[a_u\mid b_j]$。

我们发现 $\sum\limits_{j=i}^{y_i}[a_i\mid b_j]$ 是与 $l,r$ 无关的，可以尝试先求出来。我们把这个式子差分变为 $\sum\limits_{j=1}^{y_i}[a_i\mid b_j]-\sum\limits_{j=1}^{i-1}[a_i\mid b_j]$，于是变成了若干子问题，每次求 $\sum\limits_{j=1}^t[p\mid b_j]$，扫描线直接做就好了。

同理，由于每次询问只有一个 $\sum\limits_{j=r+1}^{y_u}[a_u\mid b_j]$，所以这个式子也可以用同样的方法解决，**解决完直接在对应询问减掉这个式子的值即可，后面不再提及与考虑。**

我们令 $q_i=\sum\limits_{j=i}^{y_i}[a_i\mid b_j]$。询问转化为求 $\sum\limits_{i=l}^r(q_i[x_i\le l])$。我们把这个式子差分变为 $\sum\limits_{i=1}^r(q_i[x_i\le l])-\sum\limits_{i=1}^{l-1}(q_i[x_i\le l])$，于是变成了若干子问题，每次求 $\sum\limits_{i=1}^t(q_i[x_i\le p])$，扫描线直接做就好了。

于是就做完了，时间复杂度 $O(n(\log n+d(V))+m)$。代码展示（略去快读快写部分，仅供参考，需要卡常，我交了好几发才过）：
```cpp
#include<bits/stdc++.h>
#define ls (node<<1)
#define rs (node<<1|1)
#define mid (l+r>>1)
using namespace std;
struct node{
	int l,r;
}c[1000001];
struct task{
	int d,h,v;
};
static int n,m,k,a[1000001],b[1000001],x[1000001],y[1000001],q[2000001],mx[4000001],u,z,w[1000001],tre[1000001],e[1000001];
bool is[1001];
static vector<task>g[2000001];
static vector<int>pri;
static vector<pair<int,int>>f;
static stack<int>s;
inline void build(int node,int l,int r){
	if(l==r){
		mx[node]=l;
		return;
	}
	build(ls,l,mid);
	build(rs,mid+1,r);
	if(a[mx[rs]]>=a[mx[ls]]){
		mx[node]=mx[rs];
	}
	else{
		mx[node]=mx[ls];
	}
}
inline int ask(int node,int l,int r,int i,int j){
	if(i<=l&&r<=j){
		return mx[node];
	}
	if(i<=mid&&j>mid){
		int _1=ask(ls,l,mid,i,j),_2=ask(rs,mid+1,r,i,j);
		if(a[_2]>=a[_1]){
			return _2;
		}
		else{
			return _1;
		}
	}
	else if(i<=mid){
		return ask(ls,l,mid,i,j);
	}
	else if(j>mid){
		return ask(rs,mid+1,r,i,j);
	}
	return 0;
}
inline void update(int i,int j){
	while(i<=n){
		tre[i]+=j;
		i+=i&-i;
	}
}
inline int query(int i,int j=0){
	while(i>=1){
		j+=tre[i];
		i-=i&-i;
	}
	return j;
}
inline void dfs(int i,int j){
	if(i==f.size()){
		w[j]++;
		return;
	}
	int l=1;
	for(int r=0;r<=f[i].second;r++){
		dfs(i+1,j*l);
		l=l*f[i].first;
	}
}
signed main(){
	for(int i=2;i<=1000;i++){
		if(!is[i]){
			pri.push_back(i);
		}
		for(int j:pri){
			if(i*j>1000){
				break;
			}
			is[i*j]=1;
			if(i%j==0){
				break;
			}
		}
	}
	n=read();
    m=read();
    k=read();
	for(int i=1;i<=n;i++){
		a[i]=read();
	}
	for(int i=1;i<=n;i++){
		b[i]=abs(read()-k);
	}
	for(int i=1;i<=n;i++){
		while(!s.empty()&&a[s.top()]<=a[i]){
			s.pop();
		}
		if(s.empty()){
			x[i]=1;
		}
		else{
			x[i]=s.top()+1;
		}
		s.push(i);
	}
	while(!s.empty()){
		s.pop();
	}
	for(int i=n;i>=1;i--){
		while(!s.empty()&&a[s.top()]<a[i]){
			s.pop();
		}
		if(s.empty()){
			y[i]=n;
		}
		else{
			y[i]=s.top()-1;
		}
		s.push(i);
	}
	for(int i=1;i<=n;i++){
		g[i-1].push_back(task{i,a[i],-1});
		g[y[i]].push_back(task{i,a[i],1});
	}
	build(1,1,n);
	for(int i=1;i<=m;i++){
		c[i].l=read();
	}
	for(int i=1;i<=m;i++){
		c[i].r=read();
		u=ask(1,1,n,c[i].l,c[i].r);
		g[c[i].r].push_back(task{n+i,a[u],-1});
		g[y[u]].push_back(task{n+i,a[u],1});
	}
	for(int i=1;i<=n;i++){
		if(b[i]==0){
			w[0]++;
		}
		else{
			f.clear();
			for(int j:pri){
				z=0;
				while(b[i]%j==0){
					b[i]/=j;
					z++;
				}
				if(z!=0){
					f.push_back(make_pair(j,z));
				}
			}
			if(b[i]!=1){
				f.push_back(make_pair(b[i],1));
			}
			dfs(0,1);
		}
		for(task j:g[i]){
			q[j.d]+=j.v*(w[j.h]+w[0]);
		}
	}
	for(int i=1;i<=n;i++){
		q[i]+=q[i-1];
		g[i].clear();
	}
	for(int i=1;i<=m;i++){
		e[i]=q[c[i].r]-q[c[i].l-1]-q[n+i];
		q[n+i]=0;
		g[c[i].r].push_back(task{n+i,c[i].l+1,1});
	}
	for(int i=1;i<=n;i++){
		update(x[i],q[i]-q[i-1]);
		for(task j:g[i]){
			q[j.d]+=j.v*(query(n)-query(j.h-1));
		}
	}
	for(int i=1;i<=m;i++){
		write(e[i]-q[n+i]);
        putchar(' ');
	}
	return 0;
}
```

为方便描述，设序列长度为 $n$，窗口长度为 $m$。

这里提供一个网络流的思路，首先不难想到可以构建网络流模型，以下的边$(f,w)$ 中 $f$ 代表最大流量，$w$ 代表费用，设 $S$ 为源点，$T$ 为汇点，$x_i$ 代表第 $i$ 次选择，$y_i$ 代表选择 $i$ 点，当你求第 $i$ 秒的答案时，那么相当于源点 $S$ 向 $x_1,x_2,...,x_i$ 连边 $(1,0)$，$x_i$ 节点向 $y_i,y_{i+1},y_{i+2},...,y_{i+m-1}$ 连边 $(1,0)$，对于所有 $a_i \ge 0$ 的点 $y_i$ 向 $T$ 连接 $a_i$ 条边，分别为 $(1,a_i),(1,a_i-1),...,(1,1)，(1,0)$ 。求答案就是跑一个最大费用最大流，由于除了指向源点的边都没有费用，导致不会出现有费用的点被退流的情况，故可以推知 $i$ 的答案是基于 $i-1$ 的答案基础上再选一个最大可选点。

考虑如何判断一个方案是否是合法的，那么我们假设我们当前选择每个点的可重集合为 $S$ 每个点被选择的次数为 $cnt_1,cnt_2,...,cnt_n$，当前过了 $i$ 秒钟，那我们的目标就变成了判断 $S$ 是否能找到一个前 $i$ 秒钟的匹配，如果可以找到那么说明可行，如果没找到说明不可行。那么根据Hall定理有对于 $S$ 的每一个子集 $S'$ 的邻域 $N$ 都需要满足 $|N| \ge |S'|$。那么相当于选择一个不可重集 $s$ 代表选了 $s$ 中的点，其邻域为 $N$，我们记 $|s|=\sum \limits_{x \in s}  cnt_x $ ，使得 $|s| \le |N|$ 即可，下证明只用考虑 $s$ 的值域为连续的情况，共 $n^2$ 种。

当值域不连续时，$s$ 必然可以分割成两个集合 $s_1,s_2$ 并保证 $s_1$ 中最大元素为 $max$，$s_2$ 中最小元素为 $min$ 有 $max < min$ 。当两集合 $s_1$ 和 $s_2$ 的邻域 $N_1,N_2$ 不相邻时，此时有 $|s_1| \le |N_1|$, $|s_2| \le |N_2|$ 那么就有 $|s|=|s_1|+|s_2| \le |N_1|+|N_2|=|N|$。当两集合 $s_1$ 和 $s_2$ 的邻域 $N_1,N_2$ 相邻时那么$|s \cup \{max+1\}|$ 的邻域显然也是 $N$ ，那么有 $|s| \le |s\cup\{max+1\}| \le |N|$ 。故不用考虑值域不连续的 $s$ ，证毕。

考虑这些 $n^2$ 个限制每个限制具体是什么，设 $pre_i$ 代表 $cnt_i$ 的前缀和，为方便描述，我们称集合 $s[l,r]=\{l,l+1,...,r\}$ ，设 $A_i$ 为此时不在 $s[i,n]$ 邻域里的个数，$B_i$ 为此时在 $s[1,i]$ 邻域里的个数，**注意这里的邻域大小会随着时间的变化出现新的节点而变化**，那么一个 $s[l,r]$ 的邻域大小即为 $B_r-A_{l-1}$ ，我们需要保证$\forall 1\le l \le r \le n$都有 $pre_r - pre_{l-1} \le B_r-A_{l-1}$ 移项可得 $pre_r-B_r \le pre_{l-1}-A_{l-1}$，我们分别用两个线段树维护 $pre_r-B_r$ 和$pre_{l-1}-A_{l-1}$，显然维护这两颗线段树是简单的，每次的选择 $pos$ 相当于对于两个线段树的区间 $[pos,n]$ 同时 $+1$，此时会影响的关系只有 $1\le l < pos \le r\le n$ ，我们此时需要保证 $B$ 线段树的后缀最大值 $<$ $A$ 线段树的前缀最小值即可，如果不满足的话说明这个选择是不合法的。

现在就剩最后一个问题，我们不能每次都枚举到底加入哪一个数。我们观察到如果一个数在某个时刻不能被取到的话，那么在这个时刻之后的所有时刻，这个数都不可能再次被选择，而且每次时间推移最多再多选一个数，那么我们开一个大根堆，维护此时有可能合法且最大的 $a_{pos}$ 每次判定堆顶是否合法，如果合法那么将说明这个数可能再取到那么将 $a_{pos}-1$ 再次入队并退出循环，如果不合法，说明这个数不可能再次取到并继续循环。注意这个写法可能需要标记永久化以减少常数。

代码参考
```cpp
#include<bits/stdc++.h>
#define pir pair<int,int>
#define fi first
#define se second
#define ll long long
#define void inline void
using namespace std;
const int N=1e6+5,inf=0x3f3f3f3f;
int n,m;
struct node{
	bool flag;
	int tree[4*N],lzy[4*N];
	void modify(int x,int key){
		tree[x]+=key;
		lzy[x]+=key;
	}
	void pushup(int x){
		if(flag==0)tree[x]=min(tree[2*x],tree[2*x+1]);
		else tree[x]=max(tree[2*x],tree[2*x+1]);
		tree[x]+=lzy[x];
	}
	void chg(int l,int r,int ql,int qr,int key,int x){
		if(ql<=l&&r<=qr){
			modify(x,key);
			return;
		}
		int mid=(l+r)>>1;
		if(ql<=mid)chg(l,mid,ql,qr,key,2*x);
		if(qr>mid)chg(mid+1,r,ql,qr,key,2*x+1);
		pushup(x);
	}
	void write(int l,int r,int x){
		if(l==r){
			cout<<tree[x]<<" ";
			return;
		}
		int mid=(l+r)>>1;
		write(l,mid,2*x);
		write(mid+1,r,2*x+1);
	}
	int qry(int l,int r,int ql,int qr,int x){
		if(ql<=l&&r<=qr)return tree[x];
		int mid=(l+r)>>1;
		int re=0;
		if(flag==0)re=inf;
		else re=-inf;
		if(ql<=mid){
			if(flag==0)re=min(re,qry(l,mid,ql,qr,2*x));
			else re=max(re,qry(l,mid,ql,qr,2*x));
		}
		if(qr>mid){
			if(flag==0)re=min(re,qry(mid+1,r,ql,qr,2*x+1));
			else re=max(re,qry(mid+1,r,ql,qr,2*x+1));
		}
		re+=lzy[x];
		return re;
	}
	
}sgt0,sgt1;
int a[N];
int main(){
	sgt0.flag=0;sgt1.flag=1;
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);	
	cin>>m>>n;
	priority_queue<pir>q;
	ll ans=0;
	for(int i=1;i<m;i++)cin>>a[i],q.push({a[i],i});
	for(int i=m;i<=n;i++){
		sgt1.chg(0,n,i-m+1,n,-1,1);
		sgt0.chg(0,n,i,n,-1,1);
		cin>>a[i];
		q.push({a[i],i});
		while(!q.empty()){
			auto it=q.top();
			q.pop();
			if(it.fi<0)continue;
			if(sgt0.qry(0,n,0,it.se-1,1)>sgt1.qry(0,n,it.se,n,1)){
				sgt0.chg(0,n,it.se,n,1,1);
				sgt1.chg(0,n,it.se,n,1,1);
				ans+=it.fi;
				if(it.fi>0){
					it.fi--;
					q.push(it);
				}
				break;
			}
		}
		cout<<ans<<" ";
	}
	return 0;
}
```

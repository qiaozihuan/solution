# 题意

$n$ 个点成环，有 $m$ 条限制。

每条限制形如：$u$ 顺时针到 $v$ 的长度 $\le$ 或 $\ge w$。

求总环长有几种取值。

$n,m\le 500$

# solution

有 $\le$ 和 $\ge$，考虑差分约束。

设环长为 $c$。    
设 $dis_u$ 表示从 $1$ 顺时针到 $u$ 的长度。

- $tp=1$

  - $u<v$。等价于 $dis_v-dis_u\ge w$。
  - $u>v$。等价于 $dis_u-dis_v\le c-w$。


- $tp=2$    

  - $u<v$。等价于 $dis_v-dis_u\le w$。
  - $u>v$。等价于 $dis_u-dis_v\ge c-w$。

按照 spfa 的方法建边。    
不要忘记环上相邻点本身的连边。

答案 $c$ 肯定是在一个区间内。    

可以二分左右端点 $le,rt$。    
二分的 check 就是 spfa，此时 $c=mid$。

对于 $le$：

- 如果无负环，则 $mid$ 合法，$le$ 肯定在 $mid$ 左边，即 $r\gets mid-1  $。
- 如果有负环。则求出这个负环上 $c$ 的系数 $k$。
  
  - $k<0$，则要让这个负环消失，$c$ 要变小，即 $r\gets mid-1$。
  - $k>0$，则要让这个负环消失，$c$ 要变大，即 $l\gets mid+1$。
  - $k=0$，则这个负环与 $c$ 无关，此时无解，但题目保证有解，所以不用管。


对于 $rt$：

- 如果无负环，则 $mid$ 合法，$rt$ 肯定在 $mid$ 右边，即 $l\gets mid+1  $。
- 如果有负环。则求出这个负环上 $c$ 的系数 $k$。
  
  - $k<0$，则要让这个负环消失，$c$ 要变小，即 $r\gets mid-1$。
  - $k>0$，则要让这个负环消失，$c$ 要变大，即 $l\gets mid+1$。
  - $k=0$，则这个负环与 $c$ 无关，此时无解，但题目保证有解，所以不用管。

这样就能二分出 $le,rt$。    

答案为 $rt-le+1$。    
注意判断无穷解。

# code

```cpp
#include <bits/stdc++.h>
using namespace std;

#define x first
#define y second

typedef long long ll;
typedef pair<ll,ll> PII;

int read() {
	int n=0,f=1;
	char ch=getchar();
	while(ch<'0' || ch>'9') {
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while(ch>='0' && ch<='9') {
		n=(n<<1)+(n<<3)+ch-'0';
		ch=getchar();
	}
	return f==1?n:-n;
}

void write(ll x) {
	if(x<0) {
		putchar('-');
		x=-x;
	}
	if(x>9) write(x/10);
	putchar((x%10)+'0');
}

//========================================================//

const int N=507,M=N<<1;
const ll INF=1e14;

int n,m;

//========================================================//

int h[N];
int to[M],from[M],nxt[M];
ll w1[M],w2[M];
int tot;

void add(int a,int b,int c,int d) {
	to[tot]=b,from[tot]=a,w1[tot]=c,w2[tot]=d,nxt[tot]=h[a],h[a]=tot++;
}

//========================================================//

ll dis[N];
bool st[N];
int pre[N];
queue<int> q;
int cnt[N];
bool v[N];

PII spfa(ll w) {
	for(int i=1;i<=n;i++) 
		dis[i]=INF,cnt[i]=v[i]=st[i]=0;
	while(q.size()) q.pop();
	dis[1]=0; q.push(1); st[1]=1; cnt[1]=1;
	while(q.size()) {
		int u=q.front(); q.pop();
		st[u]=0;
		for(int i=h[u];~i;i=nxt[i]) {
			int j=to[i];
			if(dis[j]>dis[u]+w1[i]*w+w2[i]) {
				dis[j]=dis[u]+w1[i]*w+w2[i];
				pre[j]=i;
				if(st[j]==0) {
					q.push(j);
					st[j]=1;
					cnt[j]++;
					if(cnt[j]>=n) {
						ll k=0;
						int x=j;
						for(;v[x]==0;x=from[pre[x]]) {
							v[x]=1;
							k+=w1[pre[x]];
						}
						return (PII){0,k};
					}
				}
			}
		}
	}
	return (PII){1,0};
}

//========================================================//

PII check(ll w) {
	return spfa(w);
}

ll mid_find_l() {
	ll l=n,r=INF;
	ll mid,res=INF;
	while(l<=r) {
		mid=(l+r)>>1;
		PII t=check(mid);
		if(t.x==1) r=mid-1,res=mid;
		else{
			if(t.y>0) l=mid+1;
			else r=mid-1;
		}
	}
	return res;
}

ll mid_find_r() {
	ll l=n,r=INF;
	ll mid,res=INF;
	while(l<=r) {
		mid=(l+r)>>1;
		PII t=check(mid);
		if(t.x==1) l=mid+1,res=mid;
		else{
			if(t.y>0) l=mid+1;
			else r=mid-1;
		}
	}
	return res;
}

//========================================================//

void input() {
	n=read(),m=read();
	memset(h,-1,sizeof h);
	for(int i=1;i<=m;i++) {
		int tp,u,v,w;
		tp=read(),u=read(),v=read(),w=read();
		if(tp==1) {
			if(u<v) {
				// dis[v]-dis[u]>=w    <=>   dis[u]<=dis[v]  -w
				add(u,v,0,-w);
			}else{
				// dis[u]-dis[v]<=c-w  <=>   dis[u]<=dis[v]+c-w
				add(u,v,1,-w);
			}
		}else{
			if(u<v) {
				// dis[v]-dis[u]<=w    <=>   dis[v]<=dis[u]  +w
				add(v,u,0,w);
			}else{
				// dis[u]-dis[v]>=c-w  <=>   dis[v]<=dis[u]-c+w
				add(v,u,-1,w);
			}
		}
	}
	for(int i=2;i<=n;i++) {
		// dis[i]-dis[i-1]>=1  <=>   dis[i-1]<=dis[i]  -1
		add(i-1,i,0,-1);
	}
	// dis[n]-dis[1]<=c-1  <=>  dis[n]<=dis[1]+c-1
	add(n,1,1,-1);	
}

void work() {
	ll le=mid_find_l();
	ll rt=mid_find_r();
	if(rt>=INF) write(-1);
	else write(rt-le+1);
}

int main() {
	input();
	work();
	return 0;
}

```

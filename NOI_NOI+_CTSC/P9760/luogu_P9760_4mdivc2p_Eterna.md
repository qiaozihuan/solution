对于 $a_i=i$ 的点，答案为 $0$。对于边 $(u,v)$，如果原图删去 $v$ 后 $a_u,a_v$ 不连通，$u$ 的答案就是 $1$。

从这些答案为 $0/1$ 的点向外多源 bfs 更新答案即可。

删去一个点直接联想到缺一分治，连通性用可撤销并查集维护。时间复杂度 $\mathcal{O}\big(m \log^2 n\big)$。极其好写。

```cpp
#include<bits/stdc++.h>
#define rd read()
#define gc getchar()
#define vector basic_string
using namespace std;
inline int read(){
	register int x=0,ss=1,s=gc;
	while(!isdigit(s)&&s!='-')s=gc;
	if(s=='-')ss=-1,s=gc;
	while(isdigit(s))x=(x<<1)+(x<<3)+(s^48),s=gc;
	return ss*x;
}
const int N=200005;
int n,m,a[N],f[N],s[N],dis[N];vector<int> g[N];queue<int> q;
struct node{
	int p,f,s;
};
inline int find(int x){
	return f[x]==x?x:find(f[x]);
}
inline void merge(int x,int y){
	if(s[x]<s[y])swap(x,y);
	s[x]+=s[y],f[y]=x;
}
inline void sol(int l,int r){
	if(l==r){
		for(int j:g[l])
			if(dis[j]>1&&find(a[j])!=find(a[l]))
				dis[j]=1,q.push(j);
		return;
	}
	int mid=l+r>>1;
	stack<node> st;
	for(int i=l;i<=mid;++i)for(int j:g[i])if(j<=mid||j>r){
		int x=find(i),y=find(j);
		if(x^y)st.push({x,f[x],s[x]}),st.push({y,f[y],s[y]}),merge(x,y);
	}
	sol(mid+1,r);
	while(st.size()){
		node t=st.top();
		f[t.p]=t.f,s[t.p]=t.s,st.pop();
	}
	for(int i=mid+1;i<=r;++i)for(int j:g[i])if(j>mid||j<l){
		int x=find(i),y=find(j);
		if(x^y)st.push({x,f[x],s[x]}),st.push({y,f[y],s[y]}),merge(x,y);
	}
	sol(l,mid);
	while(st.size()){
		node t=st.top();
		f[t.p]=t.f,s[t.p]=t.s,st.pop();
	}
}
signed main(){
	memset(dis,0x3f,sizeof dis);
	n=rd,m=rd;for(int i=1;i<=n;++i)f[i]=i,s[i]=1,a[i]=rd;
	for(int i=1,x,y;i<=m;++i)x=rd,y=rd,g[x]+=y,g[y]+=x;
	for(int i=1;i<=n;++i)if(a[i]==i)dis[i]=0,q.push(i);
	sol(1,n);
	while(q.size()){
		int u=q.front();q.pop();
		for(int i:g[u])if(dis[i]>dis[u]+1)
			dis[i]=dis[u]+1,q.push(i);
	}
	for(int i=1;i<=n;++i)cout<<(dis[i]>1e8?-1:dis[i])<<' ';
	return 0;
}
```

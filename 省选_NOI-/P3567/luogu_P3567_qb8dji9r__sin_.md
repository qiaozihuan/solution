首先，求区间严格众数有一个经典做法：摩尔投票法。这个是简单的，不会的可以看 P2397 的题解。

众数没有可合并性，但是区间严格众数的摩尔投票具有可合并性。具体维护是简单的。

考虑怎么判断一个数是否是区间严格众数。别的题解里面写的都是用主席树维护，其实不必这么麻烦。由于这个问题没有强制在线，所以我们可以离线所有询问。考虑扫描线，用一个桶维护出现次数，差分一下就可以得到答案。

代码非常好写，时间复杂度 $O(n\log n)$。

```cpp
#include<bits/stdc++.h>
using namespace std;

int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||'9'<ch){if(ch=='-')f=-1;ch=getchar();}
	while('0'<=ch&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return f*x;
}

const int N = 5e5+5;
int n, m, a[N],t[N];
int L[N],R[N],ans1[N],ans2[N];
struct Node{int x,cnt;}s[N<<2];
struct Query{int id,l,r,x;};
vector<Query>vec[N];

Node merge(Node a, Node b){
	Node res;if(a.x==b.x)res=Node{a.x,a.cnt+b.cnt}; 
	else if(a.cnt>b.cnt)res=Node{a.x,a.cnt-b.cnt};
	else res=Node{b.x,b.cnt-a.cnt};return res;
}
void build(int l, int r, int p){
	if(l==r)return s[p]=Node{a[l],1},void();int mid=l+r>>1;
	build(l,mid,p<<1),build(mid+1,r,p<<1|1);s[p]=merge(s[p<<1],s[p<<1|1]);
}
Node query(int l, int r, int L, int R, int p){
	if(L<=l&&r<=R)return s[p];int mid=l+r>>1;
	if(R<=mid)return query(l,mid,L,R,p<<1);
	if(mid<L)return query(mid+1,r,L,R,p<<1|1);
	return merge(query(l,mid,L,R,p<<1),query(mid+1,r,L,R,p<<1|1));
}

int main(){
	n=read(),m=read();for(int i=1;i<=n;i++)a[i]=read();
	build(1,n,1);for(int i=1;i<=m;i++){
		int l=read(),r=read();auto tmp=query(1,n,l,r,1);
		ans1[i]=tmp.x;vec[r].push_back(Query{i,l,r,ans1[i]});
		vec[l-1].push_back(Query{i,l,r,ans1[i]});L[i]=l,R[i]=r;
	}
	for(int i=1;i<=n;i++){
		t[a[i]]++;
		for(auto qu:vec[i]){
			if(qu.l==i+1)ans2[qu.id]-=t[qu.x];
			else ans2[qu.id]+=t[qu.x];
		}
	}
	for(int i=1;i<=m;i++)printf("%d\n",ans2[i]*2>R[i]-L[i]+1?ans1[i]:0);
	return 0;
}
```

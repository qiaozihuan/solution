提供一个比较劣的 $O(q\sqrt n\log n)$ 的做法。

首先转化一下题意，直接去算最长的区间长度是困难的，于是对于每个询问，我们可以考虑去找**最长的区间**分别往外**扩展一步**所得的那两个**与当前询问的区间无交**的点，答案就是这两个点的位置差再减 $1$。

思考了一下似乎并没有什么简单的 poly 做法，由于没有修改，那么考虑直接莫队，直接用一个 set 即可做的 $O(q\sqrt n\log n)$，实测 3s 就能过。

```cpp
#include<bits/stdc++.h>
using namespace std;
inline int read(){
	int x=0;bool f=0;char ch=getchar();
	while(ch<'0'||ch>'9')f^=(ch=='-'),ch=getchar();
	while('0'<=ch&&ch<='9')x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
	return f?-x:x;
}
const int Maxn=2e5+5,B=77;
int n,q;
struct node{
	int val,id;
	inline bool operator<(const node&b)const{
		return val<b.val;
	}
}a[Maxn],c[Maxn];
struct Query{
	int l,r,id;
}Q[Maxn];
int ans[Maxn];
int belong[Maxn];
set<int>s;
int val[Maxn],ku[Maxn];
inline void add_(int x,int p){
	if(!x)return;
	val[x]+=p;ku[x/200]+=p;
}
inline int query(){
	int now=0,res=0;
	for(int i=0;i*200<=n;i++)if(ku[i])now=i;
	for(int i=now*200;i<now*200+200;i++)if(val[i])res=i;
	return res;
}
inline void del(int x){
	if(!x)return;
	if(s.find(x)!=s.end())assert(0);
	auto it=s.lower_bound(x);
	int nxt=*it,pre=*prev(it);
	add_(nxt-pre-1,-1);
	add_(x-pre-1,1);add_(nxt-x-1,1);
	s.insert(x);
}
inline void add(int x){
	if(!x)return;
	if(s.find(x)==s.end())assert(0);
	auto it=s.find(x);
	int pre=*prev(it);it++;
	int nxt=*it;s.erase(s.find(x));
	add_(x-pre-1,-1);add_(nxt-x-1,-1);
	add_(nxt-pre-1,1);
}
int main(){
	n=read();q=read();
	s.insert(0);s.insert(n+1);
	for(int i=1;i<=n;i++){
		c[i]={read(),i};a[i]={read(),i};
		belong[i]=i/B;
	}add_(n,1);
	sort(a+1,a+1+n,[&](node i,node j){return i.val<j.val;});
	sort(c+1,c+1+n,[&](node i,node j){return i.val<j.val;});
	int qcnt=0;
	for(int i=1;i<=q;i++){
		int l=read(),r=read();
		l=lower_bound(a+1,a+1+n,(node){l,0})-a;
		r=upper_bound(c+1,c+1+n,(node){r,0})-c-1;
		Q[i]={l,r,i};
	}
	sort(Q+1,Q+1+q,[&](Query i,Query j){return belong[i.r]==belong[j.r]?(belong[i.r]&1?i.l<j.l:i.l>j.l):belong[i.r]<belong[j.r];});
	int l=1,r=n;
	for(int i=1;i<=q;i++){
		while(Q[i].l<l)add(a[--l].id);
		while(Q[i].r>r)add(c[++r].id);
		while(Q[i].l>l)del(a[l++].id);
		while(Q[i].r<r)del(c[r--].id);
		ans[Q[i].id]=query();
	}
	for(int i=1;i<=q;i++)printf("%d\n",ans[i]);
	return 0;
}

```

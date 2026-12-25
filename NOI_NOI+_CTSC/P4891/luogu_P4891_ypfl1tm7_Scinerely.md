题解区的题解目目测最快时间复杂度为 $O(n \log^2 n)$ 。这里介绍一种 $O(n \log n)$ 并且比较好写的解法。

题目中的修改分为两种，一种是对于 $A$ 序列的修改，另一种是对于 $B$ 序列的修改，并且只会将序列的权值变大。我们假设不存在对 $B$ 序列的修改，看看怎么解决这个弱化版问题。

首先，每一个位置的权值是 $\min\{c_i,b_i\}$ ，因为权值只会增加，所以 $c_i$ 也只会随着操作渐渐增加。一定存在某一个分界时刻 $t_i$ ，在 $t_i$ 之前的操作中，该位置权值为 $c_i$ ，在这之后取 $b_i$ 。

看看修改操作会产生什么影响？对于 $c$ 数组的变化为 $c_i \rightarrow \max\{c_i,y\} (i \geq x)$ ，但是因为 $c$ 数组是单调不递减的，$c_i < y$ 的部分是一个区间，那么这相当于一个区间赋值操作。根据颜色段均摊理论，只会有 $O(n+q)$ 个颜色段。我们只需要将颜色段暴力复制为 $y$ 就完成了对 $c$ 数组的维护。

问题在于，答案分为两个部分，一部分是 $c_i < b_i$ 的，一部分是 $c_i \geq b_i$ 。一个位置从 $c_i <b_i$ 变成 $c_i\geq b_i$ 的原因就是上述的区间赋值操作。假设对区间 $[l,r]$ 赋值为 $y$ ，影响到的位置就是满足 $i \in [l,r]$ ，$b_i\leq y$ 并且在这之前 $c_i < b_i$ 的那些位置。

考虑对于 $b_i$ 建立线段树维护区间最小值，如果一个节点从 $b_i > c_i$ 变成 $b_i \leq c_i$ ，就将这个位置的 $b_i$ 在线段树中赋值为 $+\infty$ ，相当于删除掉这个元素了。这样每一次赋值之后，我们就暴力找到所有区间 $[l,r]$ 内权值比 $y$ 小的位置，修改答案即可。

时间复杂度为 $O(n \log n)$ ，为啥线段树上暴力找是对的？就是因为每一个位置只会被找到一次。

现在回到原问题，我们加入对 $B$ 序列的修改。分为三类讨论：

- 原来 $b_x \leq c_x$ ，之后依然满足 $b_x\leq c_x$ ,直接修改对答案的影响就可以了。

- 原来 $b_x > c_x$ ，之后依然满足 $b_x > c_x$ 。对答案是没有影响的。

- 原来 $b_x \leq c_x$ ，但是之后就满足 $b_x > c_x$ 了。这就是最坏的情况，因为之后会导致这个位置在区间赋值的修改时，多被找到一次。但是这样之多增加 $O(\log n)$ 的时间开销，也可以接受。

所以最终时间复杂度依然是 $O((n+q) \log n)$ 。


```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
inline int read(){
	int x=0,f=1;char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-f;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=x*10+ch-'0';ch=getchar();}
	return x*f;
}
int buf[1<<10];
inline void print(int x,char ch=' '){
	if(x<0) putchar('-'),x=-x;
	int tot=0;
	do{
		buf[++tot]=x%10;
		x/=10;
	}while(x);
	for(int i=tot;i;i--)
		putchar(buf[i]+'0');
	putchar(ch);
}
const int MAXN=1e5+5,mod=1e9+7,inf=1e18;
int qpow(int a,int b){
	int ans=1,base=a;
	while(b){
		if(b&1) ans=ans*base%mod;
		base=base*base%mod;
		b>>=1;
	} 
	return ans;
}
int inv(int x){
	return qpow(x,mod-2);
}
int n,m,a[MAXN],b[MAXN],c[MAXN],ans;

struct node{
	int l,r,val;
	node(int a=0,int b=0,int c=0){
		l=a,r=b,val=c;
	}
	bool friend operator<(const node &a,const node &b){
		return a.l<b.l;
	}
};
set<node> s;
void split(int x){
	set<node>::iterator it=s.lower_bound(node(x));
	if(it->l==x) return ;
	it--;
	int l=it->l,r=it->r,val=it->val;
	s.erase(it);
	s.insert(node(l,x-1,val));
	s.insert(node(x,r,val));
}

int t[MAXN<<2];
void pushup(int i){
	t[i]=min(t[i<<1],t[i<<1|1]);
}
void update(int i,int l,int r,int k,int val){
	if(l==r)
		return (void)(t[i]=val);
	int mid=(l+r)>>1;
	if(mid>=k) update(i<<1,l,mid,k,val);
	else update(i<<1|1,mid+1,r,k,val);
	pushup(i);
}
vector<int> find(int i,int l,int r,int L,int R,int k){
	vector<int> ans;
	if(t[i]>k) return ans;
	if(l==r){
		ans.push_back(l);
		return ans;
	}
	int mid=(l+r)>>1;
	if(R<=mid)
		return find(i<<1,l,mid,L,R,k);
	if(mid<L)
		return find(i<<1|1,mid+1,r,L,R,k);
	vector<int> ls,rs;
	ls=find(i<<1,l,mid,L,mid,k);
	rs=find(i<<1|1,mid+1,r,mid+1,R,k);
	for(auto x:rs) ls.push_back(x);
	return ls;
}

struct BIT{
	int t[MAXN];
	#define lowbit(x) (x&(-x))
	int query(int x){
		int ans=0;
		for(int i=x;i;i-=lowbit(i)) ans+=t[i];
		return ans; 
	}
	void update(int x,int y){
		int val=query(x)-query(x-1);
		for(int i=x;i<=n;i+=lowbit(i)) t[i]+=y-val;
	}
}tr;

void rebuild(){
	for(int i=1;i<=n;i++) c[i]=max(c[i-1],a[i]);
	s.clear(); 
	ans=1;
	for(int i=1;i<=n;i++){
		if(b[i]<=c[i]) update(1,1,n,i,inf);
		else{
			update(1,1,n,i,b[i]);
			tr.update(i,1);
		}
		s.insert(node(i,i,c[i]));
		ans=ans*min(b[i],c[i])%mod;
	}
}
int cnt;
bool check(){
	return !cnt&&a[1]>0;
}

void solve1(int x,int y){
	split(x);
	int pos=-1;
	while(1){
		set<node>::iterator it=s.lower_bound(node(x));
		if(it==s.end()||it->val>y) break;
		pos=it->r;
		int num=tr.query(it->r)-tr.query(it->l-1);
		ans=ans*inv(qpow(it->val,num))%mod;
		s.erase(it); 
	}
	if(pos!=-1){
		vector<int> temp=find(1,1,n,x,pos,y);
		for(auto id:temp){
			tr.update(id,0);
			update(1,1,n,id,inf); 
			ans=ans*b[id]%mod;
		}
		s.insert(node(x,pos,y));
		int num=tr.query(pos)-tr.query(x-1);
		ans=ans*qpow(y,num)%mod;
	}
}

void solve2(int x,int y){
	split(x);
	int val=s.lower_bound(node(x))->val;
	if(y<=val){
		ans=ans*inv(b[x])%mod*y%mod;
		b[x]=y; 
	}
	else{
		if(b[x]<=val){
			ans=ans*inv(b[x])%mod*val%mod;
			tr.update(x,1);
			b[x]=y;
			update(1,1,n,x,b[x]);
		}
		else{
			b[x]=y;
			update(1,1,n,x,b[x]);
		}
	}
}
signed main(){
	n=read(),m=read();
	for(int i=1;i<=n;i++)
		a[i]=read();
	for(int i=1;i<=n;i++){
		b[i]=read();
		cnt+=(b[i]==0);
	}
	
	if(check()) rebuild();
	for(int i=1;i<=m;i++){
		int opt=read(),x=read(),y=read();
		if(opt==0){
			if(!check()){
				a[x]=y;
				if(check()) rebuild();
			}
			else solve1(x,y);
		}
		else{
			if(!check()){
				if(b[x]==0&&y>0) cnt--;
				b[x]=y;
				if(check()) rebuild();
			}
			else solve2(x,y);
		}
		print(ans,'\n');
	}
	return 0;
}
```

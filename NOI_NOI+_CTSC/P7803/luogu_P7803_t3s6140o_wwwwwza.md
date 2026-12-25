挺有意思的一道题。

相当于找到三个数分别表示 $J,O,I$，通过一种运算，让他们可以互相表示。

可以发现，让其分别表示 $0,1,2$，可以做到 $c_3 \equiv -c_1-c_2 \pmod 3$。

所以杂交后的 $Sa,Sb,Sc$ 只有可能被用 $0,1,2$ 次，暴搜有 $27$ 种 $S$，哈希储存。

$T$ 用线段树维护哈希值。


```cpp
#include <bits/stdc++.h>
#define int long long
using namespace std;
const int N=2e5+10;
const int p1=31,p2=73;
const int dx[9]={0,0,0,1,1,1,2,2,2};
const int dy[9]={0,1,2,0,1,2,0,1,2};
const int dz[9]={1,0,2,0,2,1,2,1,0};
const int mod=998244353;
const int inf=0x3f3f3f3f;
int n,q,l,r;
int mod1[N],mod2[N],A[N][2],B[N][2],C[N][2];
char a[N],b[N],c[N],ch;
string s;
int t(char ch){
	if(ch=='J')return 0;
	if(ch=='O')return 1;
	if(ch=='I')return 2;
}
map<pair<int,int>,bool>mp;
struct node{
	int x,y,tag;
}tree[N<<2];
void build(int rt,int l,int r){
	if(l==r){
		tree[rt].x=tree[rt].y=t(s[l]);
		return;
	}
	int mid=l+r>>1;
	build(rt*2,l,mid);
	build(rt*2+1,mid+1,r);
	tree[rt].x=tree[rt*2].x*mod1[r-mid]+tree[rt*2+1].x;
	tree[rt].y=tree[rt*2].y*mod2[r-mid]+tree[rt*2+1].y;
	tree[rt].x%=mod;tree[rt].y%=mod;
}
void work(int rt,int len,int d){
	if(d==0){
		tree[rt].x=A[len][0];
		tree[rt].y=A[len][1];
	}else if(d==1){
		tree[rt].x=B[len][0];
		tree[rt].y=B[len][1];
	}else{
		tree[rt].x=C[len][0];
		tree[rt].y=C[len][1];
	}
}
void pushdown(int rt,int l,int r){
	if(tree[rt].tag){
		tree[rt*2].tag=tree[rt].tag;
		tree[rt*2+1].tag=tree[rt].tag;
		tree[rt].tag--;
		int mid=l+r>>1;
		work(rt*2,mid-l+1,tree[rt].tag);
		work(rt*2+1,r-mid,tree[rt].tag);
		tree[rt].tag=0;
	}
}
void update(int rt,int l,int r,int x,int y,int d){
	if(x<=l&&r<=y){
		work(rt,r-l+1,d);
		tree[rt].tag=d+1;
		return;
	}
	pushdown(rt,l,r);
	int mid=l+r>>1;
	if(x<=mid)update(rt*2,l,mid,x,y,d);
	if(y>mid)update(rt*2+1,mid+1,r,x,y,d);
	tree[rt].x=tree[rt*2].x*mod1[r-mid]+tree[rt*2+1].x;
	tree[rt].y=tree[rt*2].y*mod2[r-mid]+tree[rt*2+1].y;
	tree[rt].x%=mod;tree[rt].y%=mod;
}
void print(){
	if(mp[make_pair(tree[1].x,tree[1].y)])cout <<"Yes"<<endl;
	else cout <<"No"<<endl;
}
signed main(){
	cin >>n>>a>>b>>c;
	mod1[0]=mod2[0]=1;
	for(int i=1;i<=n;i++){
		mod1[i]=mod1[i-1]*p1%mod;
		mod2[i]=mod2[i-1]*p2%mod;
		
		A[i][0]=(A[i-1][0]*p1+0)%mod;
		A[i][1]=(A[i-1][1]*p2+0)%mod;
		
		B[i][0]=(B[i-1][0]*p1+1)%mod;
		B[i][1]=(B[i-1][1]*p2+1)%mod;
		
		C[i][0]=(C[i-1][0]*p1+2)%mod;
		C[i][1]=(C[i-1][1]*p2+2)%mod;
	}
	for(int i=0;i<9;i++){
		int h1=0,h2=0;
		for(int j=0;j<n;j++){
			h1=h1*p1+(dx[i]*t(a[j])+dy[i]*t(b[j])+dz[i]*t(c[j]))%3;
			h2=h2*p2+(dx[i]*t(a[j])+dy[i]*t(b[j])+dz[i]*t(c[j]))%3;
			h1%=mod;h2%=mod;
		}
		mp[make_pair(h1,h2)]=1;
	}
	cin >>q>>s;
	s=" "+s;
	build(1,1,n);
	print();
	while(q--){
		cin >>l>>r>>ch;
		update(1,1,n,l,r,t(ch));
		print();
	}
	return 0;
}
```

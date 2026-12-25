## 思路

扫描线，扫到一个左端点就向平衡树插入一个 $x$。

每扫过一个 $i$ 就把平衡树里小于 $\lfloor \frac{a_i}{2} \rfloor $ 的 $x$ 修改成 $a_i-x$。

打一个变成相反数和加法标记就可以实现，变成相反数后需要交换左右儿子以满足二叉查找树的性质

现在需要把这棵树和剩下的树合并起来，经典的平衡树合并，不会可以上网查。

扫到一个右端点就把当时插入的数取出来。

因为我的常数太差了，然后就一直只 TLE 几个点，最后用 C++98 通过了。

## 代码


```cpp
#include<bits/stdc++.h>
#define ll long long
using namespace std;
static char pbuf[1000000],*p1=pbuf,*p2=pbuf,obuf[1000000],*o=obuf;
#define getchar() p1==p2&&(p2=(p1=pbuf)+fread(pbuf,1,1000000,stdin),p1==p2)?EOF:*p1++
#define putchar(x) (o-obuf<1000000)?(*o++=(x)):(fwrite(obuf,o-obuf,1,stdout),o=obuf,*o++=(x))
inline ll read(){
    ll x=0;
	int f=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){
        if(ch=='-') f=-1;
        ch=getchar();
    }
    while(ch>='0'&&ch<='9')
        x=(x<<1)+(x<<3)+(ch^48),ch=getchar();
    return x*f;
}
void write(ll x){
    if(x<0) putchar('-'),x=-x;
    if(x>9) write(x/10);
    putchar(x%10+'0');
}
struct flusher{~flusher(){fwrite(obuf,o-obuf,1,stdout);}}autoflush;
const int N=2e5+5;
struct node{
	int ch[2];
	ll val,tag1;
	int fa,tag2;
	int key;
}tree[N];
#define ls(p) tree[p].ch[0]
#define rs(p) tree[p].ch[1]
int root,tot;
inline int new_node(ll x){
	tot++;
	tree[tot].val=x;
	tree[tot].tag1=tree[tot].tag2=0;
	tree[tot].key=rand();
	ls(tot)=rs(tot)=0;
	return tot;
}
inline void spread1(int p,ll v){
    tree[p].tag1+=v;
    tree[p].val+=v;
}
inline void spread2(int p){
    tree[p].tag2^=1;
    tree[p].val*=-1,tree[p].tag1*=-1;
    ls(p)^=rs(p),rs(p)^=ls(p),ls(p)^=rs(p);
}
inline void push_down(int p){
	if(ls(p)){
        if(tree[p].tag2) spread2(ls(p));
        if(tree[p].tag1) spread1(ls(p),tree[p].tag1);
    }
    if(rs(p)){
        if(tree[p].tag2) spread2(rs(p));
        if(tree[p].tag1) spread1(rs(p),tree[p].tag1);
    }
	tree[p].tag1=tree[p].tag2=0;
}
inline void push_up(int p){
	tree[ls(p)].fa=tree[rs(p)].fa=p;
}
void split(int p,ll k,int &x,int &y){
	if(!p) return x=y=0,void();
	push_down(p);
	if(tree[p].val<=k){
		x=p;
		split(rs(p),k,rs(p),y);
	}
	else{
		y=p;
		split(ls(p),k,x,ls(p));
	}
	push_up(p);
}
int merge(int x,int y){
	if(!x||!y) return x|y;
	if(tree[x].key>tree[y].key){
		push_down(x);
		rs(x)=merge(rs(x),y);
		push_up(x);
		return x;
	}
	else{
		push_down(y);
		ls(y)=merge(x,ls(y));
		push_up(y);
		return y;
	}
}
inline ll mi(int x){
	while(ls(x)) push_down(x),x=ls(x);
	return tree[x].val;
}
inline void Merge(int x,int y){
	root=0;
    if(mi(x)>mi(y)) swap(x,y);
    while(y){
        int a,b;
        split(x,mi(y),a,b);
        root=merge(root,a);
        x=b,swap(x,y);
    }
    root=merge(root,x);
}
inline int ins(ll x){
	int a=0,b=0;
	split(root,x,a,b);
	root=merge(a,merge(new_node(x),b));
	return tot;
}
int n,m;
int l[N],r[N];
ll v[N],a[N];
basic_string<int> I[N],Q[N];
inline void change(int id){
	int x=0,y=0;
	split(root,a[id]>>1,x,y);
	spread2(x),spread1(x,a[id]);
	Merge(x,y);
}
int st[N],top;
inline ll query(int x){
	top=0;
	int now=x;
	while(x=tree[x].fa) st[++top]=x;
	while(top) push_down(st[top--]);
    return tree[now].val;
}
int id[N];
ll ans[N];
signed main(){
	srand(0x0d000721);
	n=read(),m=read();
	for(int i=1;i<=n;i++) a[i]=read();
    for(int i=1;i<=m;i++){
        v[i]=read(),l[i]=read(),r[i]=read();
        I[l[i]].push_back(i);
        Q[r[i]].push_back(i);
    }
    for(int i=1;i<=n;i++){
        int x;
        for(int j=0;j<I[i].size();j++) x=I[i][j],id[x]=ins(v[x]);
        change(i);
        for(int j=0;j<Q[i].size();j++) x=Q[i][j],ans[x]=query(id[x]);
    }
    for(int i=1;i<=m;i++) write(ans[i]),putchar('\n');
	return 0;
}
```

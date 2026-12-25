其实后缀平衡树可以解决这道题，而且还挺简单。

[我的后缀平衡树笔记](https://zhuanlan.zhihu.com/p/716855624)

然后这道题我们将整棵树从上面往下面所代表的字符串依次插入后缀平衡树中，然后比较两个位置的大小，就是先比较原位置的字符大小，在比较它们父亲的字典序大小，然后排名第 $i$ 的字符串的节点编号，我们可以通过直接遍历整个后缀平衡树得到，因为后缀平衡树是一个二叉搜索树，所以按照左儿子，自己，右儿子的顺序依次给排名就可以了，时间复杂度 $O(n\log n)$。

## Code
```cpp
#include<bits/stdc++.h>
#define ll long long  
#define ls(x) (tr[x].l)
#define rs(x) (tr[x].r)
#define Debug(...) fprintf(stderr, __VA_ARGS__)
#define For(i,a,b) for(int i=a,i##end=b;i<=i##end;i++)
#define Rof(i,a,b) for(int i=a,i##end=b;i>=i##end;i--)
#define rep(i,  b) for(int i=1,i##end=b;i<=i##end;i++)
using namespace std;
const int N=8e5+5,base=999983,Mod=998244353;
const ll inf=1e16;
//char buf[(1<<21)+5],*p1,*p2;
//#define getchar() (p1==p2&&(p2=(p1=buf)+fread(buf,1,1<<21,stdin),p1==p2)?EOF:*p1++)
inline void chmx(int &x,int y){(x<y)&&(x=y);}
inline void chmn(int &x,int y){(x>y)&&(x=y);}
inline void Add(int &x,int y){(x=x+y+Mod)%=Mod;}
inline int read(){
	int f=0,x=0;
	char ch=getchar();
	while(!isdigit(ch)){f|=(ch=='-');ch=getchar();}
	while(isdigit(ch)){x=(x<<3)+(x<<1)+(ch^48);ch=getchar();}
	return f?-x:x;
}
void print(int n){
    if(n<0){
        putchar('-');
        n*=-1;
    }
    if(n>9) print(n/10);
    putchar(n%10+'0');
}
int n,m;
char s[N],op[11],t[N];
struct _Tree{
	ll v;
	int l,r,s,key;
};int fa[N];
int sa[N];
struct SAT{
	_Tree tr[N];int rt,cnt;
	inline int chk(int x,int y){
		if(s[x]>s[y]||s[x]==s[y]&&tr[fa[x]].v>tr[fa[y]].v)
			return 1;
		else if(s[x]==s[y]&&tr[fa[x]].v==tr[fa[y]].v)
			return 0;
		else return -1;
	}
	inline void pushup(int x){
		tr[x].s=tr[ls(x)].s+tr[rs(x)].s+1;
	}
	void dfs(int x,ll l,ll r){
		tr[x].v=l+r>>1;
		if(ls(x))dfs(ls(x),l,tr[x].v-1);
		if(rs(x))dfs(rs(x),tr[x].v+1,r);
	}
	inline void zig(int &x,ll l,ll r){
		int q=ls(x);
		ls(x)=rs(q);
		rs(q)=x;
		pushup(x),pushup(q);
		dfs(q,l,r);x=q;
	}
	inline void zag(int &x,ll l,ll r){
		int q=rs(x);
		rs(x)=ls(q);
		ls(q)=x;
		pushup(x),pushup(q);
		dfs(q,l,r);x=q;
	}
	int merge(int x,int y){
		if(!x||!y)return x|y;
		if(tr[x].key<tr[y].key){
			rs(x)=merge(rs(x),y);
			pushup(x);
			return x;
		}
		else{
			ls(y)=merge(x,ls(y));
			pushup(y);
			return y;
		}
	}
	void ins(int &x,int p,ll l,ll r){
		if(!x){
			tr[p].l=tr[p].r=0;
			tr[p].key=rand();
			tr[p].v=(l+r)/2;
			tr[p].s=1;
			x=p;
			return ;
		}
		if(chk(x,p)>0){
			ins(ls(x),p,l,tr[x].v-1);
			pushup(x);
			if(tr[x].key>tr[ls(x)].key)
				zig(x,l,r);
		}
		else{
			ins(rs(x),p,tr[x].v+1,r);
			pushup(x);
			if(tr[x].key>tr[rs(x)].key)
				zag(x,l,r);
		}
	}
	void del(int &x,int p,ll l,ll r){
		if(!x)return;
		if(chk(x,p)==0){
			x=merge(ls(x),rs(x));
			if(x) dfs(x,l,r);
			return;
		}
		if(chk(x,p)>0)
			del(ls(x),p,l,tr[x].v-1);
		else del(rs(x),p,tr[x].v+1,r);
		pushup(x);
	}
	void getsa(int x) {
		if (!x) return;
		getsa(ls(x));
		sa[++cnt]=x;
		getsa(rs(x));
	}
}sat;
inline void gstr(char s[],int p){
    int len=strlen(s);
    For(i,0,len-1){
        p=(p*131+i)%len;
        swap(s[i],s[p]);
    }
}
signed main(){
	// ios::sync_with_stdio(false);
	// cin.tie(0); cout.tie(0);
	n=read();
	For(i,2,n) fa[i]=read();
	scanf("%s",s+1);
	For(i,1,n) sat.ins(sat.rt,i,1,inf);
	sat.getsa(sat.rt);
	For(i,1,n)printf("%lld ",sa[i]);
#ifdef LOCAL
    Debug("\nMy Time: %.3lfms\n", (double)clock() / CLOCKS_PER_SEC);
#endif
	return 0;
}
```

首先按位贪心比较显然，然后把与和或拆成两个题也比较显然，分别考虑怎么做这两个题。

记 $w$ 为位数，即 $32$。

- 与

  因为这里是与，所以我们是否异或 $s$ 其实是取决于 $s$ 的第一位的。

  换而言之，如果当前数在 $s$ 的首位为 $0$，我们就需要异或这个。

  证明是很容易的：为了 $s$ 的第一位放弃后面的所有位一定是优的。

  对于每一个询问，逐位处理。考虑什么情况下可以计入答案，什么情况下不能计入答案：

  - 若 $s$ 的当前位为 $0$

    &#x20;是否异或 $s$ 是没有影响的，计入答案的要求是区间内这一位都为 $1$。

  - 若 $s$ 的当前位为 $1$

    &#x20;那么就是要改的点这一位为 $0$，不改的点这一位为 $1$。换而言之，区间内不能存在“不改的点且这一位为 $0$”或“要改的点这一位为 $1$”。

  ---

  有一个很经典的套路：要求一个区间里没有某个东西，等价于上一次出现这个东西在其左端点的左侧。

  然后就比较显然了。维护 $pre_{x,op}$ 代表 $x$ 位置为 $op$ 的上一个数的出现位置，$last_{x,y,op_1,op_2}$ 代表上一个 $x$ 位置为 $op_1$ 且 $y$ 位置为 $op_2$ 的数的出现位置。

  设当前位为 $i$，$s$ 的最高位为 $h$。

  $s$ 当前位为 $0$ 就等价于判断 $pre_{i,0}$ 是否在左端点左侧。

  $s$ 当前位为 $1$ 就等价于判断 $\max(last_{h,i,1,0},last_{h,i,0,1})$，分别代表“不改的不能为 $0$”和“要改的不能为 $1$”。

  这个写出来是 $O(n w^2+qw)$ 的。

- 或

  首先发现区间长度大于 $w$ 就是区间或和 $s$ 的或。

  证明比较简单：每一次异或如果有效，必定会把 $s$ 的至少一位搬过来，所以显然最多需要 $w$ 个。

  证明的时候应该也会有感觉：这个上限比较松。具体的，这个上限其实是 $\log w$。

  然后思路就很清晰了，$>\log w$ 的部分直接线段树就行了，$\le \log w$ 的部分直接 $2^{\log w} \log w$ 的二进制枚举即可。

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define int unsigned int
#define ull unsigned long long
using namespace std;

const int N=5e5+5,M=35;
int a[N],tag[M];ull ans;
int pre[M][2],last[M][M][2][2];
struct edge{int l,x,id;};vector<edge> v[N];
struct item{//区间 or 线段树
	#define ls(p) (p<<1)
	#define rs(p) ((p<<1)|1)
	#define mid ((l+r)>>1) 
	static const int M=2e6+5;
	struct node{int sum;}tr[M];

	inline void build(int p,int l,int r){
		if(l==r){tr[p].sum=a[l];return;}
		build(ls(p),l,mid);build(rs(p),mid+1,r);
		tr[p].sum=(tr[ls(p)].sum|tr[rs(p)].sum);
	}

	inline int ask(int p,int l,int r,int x,int y){
		if(x<=l && r<=y) return tr[p].sum;
		if(y<=mid) return ask(ls(p),l,mid,x,y);
		else if(x>mid) return ask(rs(p),mid+1,r,x,y);
		else return (ask(ls(p),l,mid,x,y)|ask(rs(p),mid+1,r,x,y));
	}

	#undef ls(p)
	#undef rs(p)
	#undef mid
}Tr;
/*
pre[x][op] 代表第 x 位为 op 的上一个点的位置
last[x][y][op1][op2] 代表第 x 位为 op1，第 y 位为 op2 的上一个点的位置 
*/

inline int read(){
	int s=0,f=1;char ch=getchar();
	while(!isdigit(ch)){if(ch=='-') f=-1;ch=getchar();}
	while(isdigit(ch)) s=(s<<3)+(s<<1)+(ch^48),ch=getchar();
	return s*f;
}

signed main(){
	int op;cin>>op;
	int n,q;cin>>n>>q;
	for(int i=1;i<=n;i++) a[i]=read();	
	if(op==1){
		for(int i=1;i<=q;i++){
			int l=read(),r=read(),x=read();
			v[r].push_back({l,x,i});
		}
		for(int i=1;i<=n;i++){
			//放入当前点，更新 pre 和 last 
			for(int j=0;j<32;j++) tag[j]=((a[i]&(1ll<<j))?1:0);
			for(int j=0;j<32;j++){
				pre[j][tag[j]]=i;
				for(int k=0;k<32;k++) last[j][k][tag[j]][tag[k]]=i;
			}
			//处理挂在当前点上的询问
			for(auto tmp:v[i]){
				int l=tmp.l,x=tmp.x,p=-1;ull now=0;
				for(int j=31;j>=0;j--)
					if(x&(1ll<<j)){p=j;break;}
				if(p!=-1) now|=(1ll<<p);//x 的最高位一定是可行的 
				for(int j=0;j<32;j++){
					if(j==p) continue;
					if(x&(1ll<<j)){//x 的这一位为 1，要求是不改的全都为 1，改的全都为 0
						if(max(last[p][j][0][1],last[p][j][1][0])<l) now|=(1ll<<j); 
					}else{//x 的这一位为 0，要求是全都为 1 
						if(pre[j][0]<l) now|=(1ll<<j);
					}
				}
				ans+=(1ull*now*tmp.id);
			} 
		}
		cout<<ans;
	}else{
		Tr.build(1,1,n);
		for(int T=1;T<=q;T++){
			int l=read(),r=read(),x=read(),len=(r-l+1);
			if(len<=6){//直接二进制枚举是否异或 
				int maxn=0;
				for(int i=0;i<(1ll<<len);i++){
					int now=0;
					for(int j=0;j<len;j++){
						if(i&(1ll<<j)) now|=(a[l+j]^x);
						else now|=a[l+j];
					}
					maxn=max(maxn,now);
				}
				ans+=(1ull*T*maxn);
			}else ans+=(1ull*T*(Tr.ask(1,1,n,l,r)|x));//原 or 值与 x 的或 
		}
		cout<<ans;
	}
	return 0;
}
```
:::

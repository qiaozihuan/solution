根据观察题目，我们不难发现事实上对一个区间与其他区间有贡献的点只有每个区间两边的点，所以我们可以用线段树直接维护区间的最左边和最右边，再在合并区间是计算每个区间的答案，这样就可以愉快的 WA 了。

事实上本题目最大毒瘤在于取模，因为取模后可能会大变小，小变大，无法通过上述方法在 $\log$ 内维护。

接着观察题目，我们发现如果有两个数 $a_i$，$a_j$
满足 $a_i>a_j$ 且 $j>i$。

假设经过一次区间加法后 $a_i+c \ge p$ 且 $a_j+c<p$，那么这时所有包含这一对的区间答案都减一，反之亦然。

分析所有情况，我们发现可以把每一段分成递增、递减、一大一小交叉这三种情况。

在递增的情况下，一开始答案为 $0$。经过加法后：如果最后的数大于 $p$，那必定会给答案贡献 $1$。如果第一个数也大于 $p$，说明所有的数都被取模过，则将最后的数贡献的答案 $-1$。

在递减的情况下，一开始答案为 $len-1$。经过加法后：如果第一个的数大于 $p$，那么会使答案减少一对。如果最后的数也大于 $p$，那么说明所有的数都被取过模，则将第一个数产生的 $-1$ 抵消掉（相当于 $+1$）。

在交叉排列的情况下，一开始答案为 $\lfloor \frac{len}{2} \rfloor$。经过加法后：如果第一个数较大，且现在第一个数大于 $p$，则答案会减少一对；如果最后的数较大，且最后的数大于 $p$，则答案会增加一对。如果第一个数较小，且第一个数大于 $p$，则这一对不变，但因为后一位变小，所以会使答案 $-1$；如果最后的数较小且最后的数大于 $p$，则这一对不变，但因为前一位变小，所以会使答案 $+1$。

总结规律发现，当 $al\ge p$ 时，$ans-1$。

当 $ar\ge p$ 时，$ans+1$。

所以我们在之前代码的基础上在 pushdown 和 modify 里加上特判就行了。

详见代码。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define ls(x) (x*2)
#define rs(x) (x*2+1)
const ll N=2e5+10;
inline int read(){char c=getchar();int a=0,b=1;while(c<'0'||c>'9')b=(c=='-'?-1:b),c=getchar();while(c>='0'&&c<='9')a=a*10+(c^48),c=getchar();return a*b;}inline void write(int x){if(x<0)putchar('-'),x=-x;if(x>9)write(x/10);putchar(x%10+'0');}
ll a[N],n,p,m;
struct mqm{
	ll val,al,ar;//val 答案 al 最左边的数 ar 最右边的数
};
struct xds{
	mqm tr[N<<2];
	ll lt[N<<2];
	mqm marge(mqm sl,mqm sr){// 合并区间
		mqm res;res.val=sl.val+sr.val;
		res.al=sl.al%p;
		res.ar=sr.ar%p;
		if(sl.ar>sr.al)res.val++;
		return res;
	}
	void hard(ll u,ll c){//加法特判
		tr[u].al+=c;tr[u].ar+=c;lt[u]=(lt[u]+c)%p;
		if(tr[u].al>=p){
			tr[u].val--;tr[u].al-=p;
		}
		if(tr[u].ar>=p){
			tr[u].val++;tr[u].ar-=p;
		}
	}
	void pushdown(ll u,ll l,ll r){//下传相当于两个hard
		hard(ls(u),lt[u]);hard(rs(u),lt[u]);
		lt[u]=0;
	}
	void build(ll u,ll l,ll r){//建树
		lt[u]=0;
		if(l==r){
			tr[u].val=0;
			tr[u].al=tr[u].ar=a[l];
			return;
		}
		ll mid=(l+r)/2;
		build(ls(u),l,mid);build(rs(u),mid+1,r);
		tr[u]=marge(tr[ls(u)],tr[rs(u)]);//合并左儿子 右儿子
	}
	void xg(ll u,ll l,ll r,ll ql,ll qr,ll val){
		if(ql<=l&&r<=qr){
			hard(u,val);//加
			return;
		}
		pushdown(u,l,r);
		ll mid=(l+r)/2;
		if(ql<=mid)xg(ls(u),l,mid,ql,qr,val);
		if(qr>mid)xg(rs(u),mid+1,r,ql,qr,val);
		tr[u]=marge(tr[ls(u)],tr[rs(u)]);
	}
	mqm find(ll u,ll l,ll r,ll ql,ll qr){
		if(ql<=l&&r<=qr){
			return tr[u];
		}
		pushdown(u,l,r);
		ll mid=(l+r)/2;
		if(qr<=mid)return find(ls(u),l,mid,ql,qr);
		if(ql>mid)return find(rs(u),mid+1,r,ql,qr);
		return marge(find(ls(u),l,mid,ql,qr),find(rs(u),mid+1,r,ql,qr));//由于线段树遍历是按dfs序，所以find左边右边的两个区间一定相连
	}
}jb;
int main(){
	n=read();m=read();p=read();
	for(ll i=1;i<=n;i++){
		ll sss=read();a[i]=sss;a[i]%=p;//记得模
	}
	jb.build(1,1,n);
	while(m--){
		ll zt=read();
		if(zt==1){
			ll l=read(),r=read(),val=read();val%=p;//记得模
			jb.xg(1,1,n,l,r,val);
		}else{
			ll l=read(),r=read();
			mqm ans=jb.find(1,1,n,l,r);
			write(ans.val);putchar('\n');
		}
	}
} 
```

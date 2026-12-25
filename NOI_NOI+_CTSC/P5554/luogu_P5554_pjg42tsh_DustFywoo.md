## 思路

### Prat 1：拆式子

发现已经给了我们一个关于高度的式子：

$$
h=-\frac{1}{2}gt^{2}+vt+a
$$

然后我们要考虑在时刻 $l$ 篮球才出发，所以要考虑 $l$ 得到因素，所以得到一个式子：

$$
h=-\frac{1}{2}g(t-l)^{2}+v(t-l)+a
$$

然后我们考虑拆开这两个括号，得到：

$$
h=-\frac{1}{2}gt^{2}+gtl-\frac{1}{2}gl^{2}+vt-vl+a
$$

合并一下带 $v$ 的项，得到：

$$
h=(gl+v)t-\frac{1}{2}gt^{2}-\frac{1}{2}gl^{2}-vl+a
$$

### Part 2：套李超

发现这个式子可以看作是一次函数，前面的部分 $(gl+v)$ 相当于是斜率，后面的部分 $-\frac{1}{2}gl^{2}-vl+a$ 就是截距。

可以看到还有一个项 $-\frac{1}{2}gt^{2}$ 我们没有把它列出来，因为这是一个不跟 $a,v,l,r$ 有关的固定值，我们直接把它算出来就好了。

不过看到是一次函数又有什么用？

有的，兄弟有的。

我们可以用李超线段树。（[不会的点这里](https://www.luogu.com.cn/problem/P4097)）

然后就没了。

如果你像我一样怕空间不够，可以把时刻存下来离散化。

### Part 3：代码

```
#include<bits/stdc++.h>
using namespace std;
#define ll long long
#define V vector
#define FOR(i,a,b) for(int (i)=(int)(a);(i)<=(int)(b);(i)++)
#define pb push_back
const int N=2e6+10;
#define db long double
const db INF=1e14,g=9.8,eps=1e-5;
V<db>vec;
struct line{
	db k,b;
	db calc(int x){
		return k*vec[x-1]+b;
	}
}p[N];
int tag[N<<2];
#define ls(x) (x<<1)
#define rs(x) (x<<1|1)
#define mid ((l+r)>>1)
void update(int x,int l,int r,int L,int R,int k){
	if(l>R||r<L) return;
	if(l>=L&&r<=R){
		if(!tag[x]){
			tag[x]=k;
			return;
		}
		if(p[k].calc(mid)-p[tag[x]].calc(mid)>eps) swap(tag[x],k);
		if(p[k].calc(l)-p[tag[x]].calc(l)>eps) update(ls(x),l,mid,L,R,k);
		if(p[k].calc(r)-p[tag[x]].calc(r)>eps) update(rs(x),mid+1,r,L,R,k);
		return;
	}
	update(ls(x),l,mid,L,R,k);
	update(rs(x),mid+1,r,L,R,k);
}
db query(int x,int l,int r,int pos){
	if(l>pos||r<pos) return -INF;
	db ans=p[tag[x]].calc(pos);
	if(l==r) return ans;
	return max({ans,query(ls(x),l,mid,pos),query(rs(x),mid+1,r,pos)});
}
struct node{
	int op;
	db a,v,l,r;
}q[N];
signed main(){
	ios::sync_with_stdio(false);cin.tie(0);
	int n,cnt=0;cin>>n;
	p[0]={0,-INF};
	FOR(i,1,n){
		string s;cin>>s;
		if(s=="add"){
			db a,v,l,r;cin>>a>>v>>l>>r;
			q[i]={0,a,v,l,r};
			vec.pb(l);vec.pb(r);
		}else{
			db pos;cin>>pos;
			q[i]={1,pos,0,0,0};
			vec.pb(pos);
		}
	}
	sort(vec.begin(),vec.end());
	vec.erase(unique(vec.begin(),vec.end()),vec.end());
	int siz=vec.size();
	FOR(i,1,n){
		if(!q[i].op){
			db a=q[i].a,v=q[i].v,l=q[i].l,r=q[i].r;
			p[++cnt]={g*l+v,-0.5*g*l*l-v*l+a};
			int L=lower_bound(vec.begin(),vec.end(),l)-vec.begin()+1;
			int R=lower_bound(vec.begin(),vec.end(),r)-vec.begin()+1;
			update(1,1,siz,L,R,cnt);
		}else{
			db t=q[i].a;
			int pos=lower_bound(vec.begin(),vec.end(),t)-vec.begin()+1;
			db ans=query(1,1,siz,pos);
			if(ans==-INF) cout<<"Undefined\n";
			else{
				ans-=0.5*g*t*t;
				cout<<fixed<<setprecision(6)<<ans<<"\n";
			}
		}
	}
	return 0;
}

```

写了个最麻烦的做法。

不妨先把前后缀的空行空列删掉，注意删除前缀时需要有一定偏移量。

把题面转化为 $A\oplus B\oplus C$ 是全 $0$ 矩阵。那么要么有两个矩阵左上角重合，要么是一个的左上角在另一个的第一行，还有一个左上角在后者的第一列。只有这几种情况，因为除了这种情况第一行或者第一列都会消不掉。

左上角重合的话枚举是哪两个即可。没有左上角重合的话，显然第一行必须用两个矩阵消空，那么显然第一个 $1$ 会移动至重合。容易发现两个的顺序没有区别，因此也是枚举是哪两个即可。

两种情况每种需要枚举三次，一共六个分支，代码长度达到了惊人的 6KB。不过可以复制一堆东西来着。
:::success[code]
```
#include<bits/stdc++.h>
using namespace std;
#define int long long
#define i128 __int128_t
#define u128 __uint128_t
#define i32 signed
#define u32 unsigned
#define i16 short
#define u16 u32 i16
#define ll long long
#define ull u32 ll
#define fi first
#define se second
#define pii pair<int,int>
#define pll pair<ll,ll>
#ifdef int
#define inf (int)(1e18)
#define popc(x) __builtin_popcountll(x)
#define ctz(x) __builtin_ctzll(x)
#define clz(x) __builtin_clzll(x)
#else
#define inf (int)(1e9)
#define infl (ll)(1e18)
#define popc(x) __builtin_popcount(x)
#define ctz(x) __builtin_ctz(x)
#define clz(x) __builtin_clz(x)
#define popcl(x) __builtin_popcountll(x)
#define ctzl(x) __builtin_ctzll(x)
#define clzl(x) __builtin_clzll(x)
#endif
#define push emplace
#define pb emplace_back
#define pf emplace_front
#define ppb pop_back
#define ppf pop_front
#define fileio(x) freopen(x".in","r",stdin);freopen(x".out","w",stdout)
const int N=2e3+10,mod=1e9+7;
int a[N][N],b[N][N],c[N][N],d[N][N];
int na,ma,nb,mb,nc,mc,nd,md;
int dx,dy;
int dtl;
void chka()
{
	int mnh=1e18,mxh=0,mnl=1e18,mxl=0;
	for(int i=1;i<=na;i++) for(int j=1;j<=ma;j++) if(a[i][j])
	{
		mnh=min(mnh,i);
		mxh=max(mxh,i);
		mnl=min(mnl,j);
		mxl=max(mxl,j);
	}
	dx+=mnh-1,dy+=mnl-1;
	if(!mxh){na=ma=0;return;}
	na=mxh-mnh+1,ma=mxl-mnl+1;
	for(int i=1;i<=na;i++) for(int j=1;j<=ma;j++) d[i][j]=a[i+mnh-1][j+mnl-1];
	memset(a,0,sizeof(a));
	for(int i=1;i<=na;i++) for(int j=1;j<=ma;j++) a[i][j]=d[i][j];
}
void chkb()
{
	int mnh=1e18,mxh=0,mnl=1e18,mxl=0;
	for(int i=1;i<=nb;i++) for(int j=1;j<=mb;j++) if(b[i][j])
	{
		mnh=min(mnh,i);
		mxh=max(mxh,i);
		mnl=min(mnl,j);
		mxl=max(mxl,j);
	}
	dx-=mnh-1,dy-=mnl-1;
	if(!mxh){nb=mb=0;return;}
	nb=mxh-mnh+1,mb=mxl-mnl+1;
	for(int i=1;i<=nb;i++) for(int j=1;j<=mb;j++) d[i][j]=b[i+mnh-1][j+mnl-1];
	memset(b,0,sizeof(b));
	for(int i=1;i<=nb;i++) for(int j=1;j<=mb;j++) b[i][j]=d[i][j];
}
void chkc()
{
	int mnh=1e18,mxh=0,mnl=1e18,mxl=0;
	for(int i=1;i<=nc;i++) for(int j=1;j<=mc;j++) if(c[i][j])
	{
		mnh=min(mnh,i);
		mxh=max(mxh,i);
		mnl=min(mnl,j);
		mxl=max(mxl,j);
	}
	if(!mxh){nc=mc=0;return;}
	nc=mxh-mnh+1,mc=mxl-mnl+1;
	for(int i=1;i<=nc;i++) for(int j=1;j<=mc;j++) d[i][j]=c[i+mnh-1][j+mnl-1];
	memset(c,0,sizeof(c));
	for(int i=1;i<=nc;i++) for(int j=1;j<=mc;j++) c[i][j]=d[i][j];
}
void fab()
{
	int pa=0,pb=0;
	for(int i=1;i<=ma;i++) if(a[1][i]){pa=i;break;}
	for(int i=1;i<=mb;i++) if(b[1][i]){pb=i;break;}
	int px=pb-pa;
	dtl=-px;
	nd=max(na,nb);
	int la=1,ra=ma,lb=1-px,rb=mb-px;
	int t=min(la,lb)-1;
	la-=t,ra-=t,lb-=t,rb-=t;
	md=max(ra,rb);
	memset(d,0,sizeof(d));
	for(int i=1;i<=na;i++) for(int j=la;j<=ra;j++) d[i][j]^=a[i][j-la+1];
	for(int i=1;i<=nb;i++) for(int j=lb;j<=rb;j++) d[i][j]^=b[i][j-lb+1];
}
void fac()
{
	int pa=0,pc=0;
	for(int i=1;i<=ma;i++) if(a[1][i]){pa=i;break;}
	for(int i=1;i<=mc;i++) if(c[1][i]){pc=i;break;}
	int px=pc-pa;
	nd=max(na,nc);
	int la=1,ra=ma,lc=1-px,rc=mc-px;
	int t=min(la,lc)-1;
	la-=t,ra-=t,lc-=t,rc-=t;
	dtl=la-1;
	md=max(ra,rc);
	memset(d,0,sizeof(d));
	for(int i=1;i<=na;i++) for(int j=la;j<=ra;j++) d[i][j]^=a[i][j-la+1];
	for(int i=1;i<=nc;i++) for(int j=lc;j<=rc;j++) d[i][j]^=c[i][j-lc+1];
}
void fbc()
{
	int pb=0,pc=0;
	for(int i=1;i<=mb;i++) if(b[1][i]){pb=i;break;}
	for(int i=1;i<=mc;i++) if(c[1][i]){pc=i;break;}
	int px=pc-pb;
	dtl=px;
	nd=max(nb,nc);
	int lb=1,rb=mb,lc=1-px,rc=mc-px;
	int t=min(lb,lc)-1;
	lb-=t,rb-=t,lc-=t,rc-=t;
	dtl=lb-1;
	md=max(rb,rc);
	memset(d,0,sizeof(d));
	for(int i=1;i<=nb;i++) for(int j=lb;j<=rb;j++) d[i][j]^=b[i][j-lb+1];
	for(int i=1;i<=nc;i++) for(int j=lc;j<=rc;j++) d[i][j]^=c[i][j-lc+1];
}
signed main()
{
	// fileio("pattern");
	ios::sync_with_stdio(0);
	cin.tie(0),cout.tie(0);
	cin>>na>>ma;
	for(int i=1;i<=na;i++)
	{
		string s;
		cin>>s;
		for(int j=0;j<ma;j++) a[i][j+1]=(s[j]=='*');
	}
	cin>>nb>>mb;
	for(int i=1;i<=nb;i++)
	{
		string s;
		cin>>s;
		for(int j=0;j<mb;j++) b[i][j+1]=(s[j]=='*');
	}
	cin>>nc>>mc;
	for(int i=1;i<=nc;i++)
	{
		string s;
		cin>>s;
		for(int j=0;j<mc;j++) c[i][j+1]=(s[j]=='*');
	}
	chka(),chkb(),chkc();
	//a,b 左上角对齐
	nd=max(na,nb),md=max(ma,mb);
	for(int i=1;i<=nd;i++) for(int j=1;j<=md;j++) d[i][j]=a[i][j]^b[i][j];
	// for(int i=1;i<=nd;i++) {for(int j=1;j<=md;j++) cout<<d[i][j];cout<<'\n';}
	int x=0,y=0;
	for(int i=1;i<=nd;i++){for(int j=1;j<=md;j++) if(d[i][j]){x=i,y=j;break;}if(x) break;}
	if(!nc)
	{
		if(x) cout<<"NO";
		else cout<<"YES\n"<<0+dy<<' '<<0+dx;
		return 0;
	}
	int tx=0,ty=0;
	for(int i=1;i<=nc;i++){for(int j=1;j<=mc;j++) if(c[i][j]){tx=i,ty=j;break;}if(tx) break;}
	int px=x-tx,py=y-ty;
	bool ok=1;
	for(int i=1;ok&&i<=max({na,nb,nc});i++) for(int j=1;ok&&j<=max({ma,mb,mc});j++)
	{
		int ti=i+px,tj=j+py;
		int dx=(ti>=1&&ti<=nd&&tj>=1&&tj<=md?d[ti][tj]:0);
		if(dx!=c[i][j]) ok=0;
	}
	if(ok){cout<<"YES\n"<<0+dy<<' '<<0+dx;return 0;}
	//a,c 左上角对齐
	nd=max(na,nc),md=max(ma,mc);
	for(int i=1;i<=nd;i++) for(int j=1;j<=md;j++) d[i][j]=a[i][j]^c[i][j];
	x=0,y=0;
	for(int i=1;i<=nd;i++){for(int j=1;j<=md;j++) if(d[i][j]){x=i,y=j;break;}if(x) break;}
	tx=0,ty=0;
	for(int i=1;i<=nb;i++){for(int j=1;j<=mb;j++) if(b[i][j]){tx=i,ty=j;break;}if(tx) break;}
	px=x-tx,py=y-ty;
	ok=1;
	for(int i=1;ok&&i<=max({na,nb,nc});i++) for(int j=1;ok&&j<=max({ma,mb,mc});j++)
	{
		int ti=i+px,tj=j+py;
		int dx=(ti>=1&&ti<=nd&&tj>=1&&tj<=md?d[ti][tj]:0);
		if(dx!=b[i][j]) ok=0;
	}
	if(ok){cout<<"YES\n"<<py+dy<<' '<<px+dx;return 0;}
	//b,c 左上角对齐
	nd=max(nb,nc),md=max(mb,mc);
	for(int i=1;i<=nd;i++) for(int j=1;j<=md;j++) d[i][j]=b[i][j]^c[i][j];
	x=0,y=0;
	for(int i=1;i<=nd;i++){for(int j=1;j<=md;j++) if(d[i][j]){x=i,y=j;break;}if(x) break;}
	tx=0,ty=0;
	for(int i=1;i<=na;i++){for(int j=1;j<=ma;j++) if(a[i][j]){tx=i,ty=j;break;}if(tx) break;}
	px=x-tx,py=y-ty;
	ok=1;
	for(int i=1;ok&&i<=max({na,nb,nc});i++) for(int j=1;ok&&j<=max({ma,mb,mc});j++)
	{
		int ti=i+px,tj=j+py;
		int dx=(ti>=1&&ti<=nd&&tj>=1&&tj<=md?d[ti][tj]:0);
		if(dx!=a[i][j]) ok=0;
	}
	if(ok){cout<<"YES\n"<<-py+dy<<' '<<-px+dx;return 0;}
	//只有 a,b 第一行对齐
	fab();
	x=0,y=0;
	for(int i=1;i<=nd;i++){for(int j=1;j<=md;j++) if(d[i][j]){x=i,y=j;break;}if(x) break;}
	tx=0,ty=0;
	for(int i=1;i<=nc;i++){for(int j=1;j<=mc;j++) if(c[i][j]){tx=i,ty=j;break;}if(tx) break;}
	px=x-tx,py=y-ty;
	ok=1;
	for(int i=1;ok&&i<=max(nc,nd);i++) for(int j=1;ok&&j<=max(mc,md);j++)
	{
		int ti=i+px,tj=j+py;
		int dx=(ti>=1&&ti<=nd&&tj>=1&&tj<=md?d[ti][tj]:0);
		if(dx!=c[i][j]) ok=0;
	}
	if(ok){cout<<"YES\n"<<dtl+dy<<' '<<0+dx;return 0;}
	//只有 a,c 第一行对齐
	fac();
	x=0,y=0;
	for(int i=1;i<=nd;i++){for(int j=1;j<=md;j++) if(d[i][j]){x=i,y=j;break;}if(x) break;}
	tx=0,ty=0;
	for(int i=1;i<=nb;i++){for(int j=1;j<=mb;j++) if(b[i][j]){tx=i,ty=j;break;}if(tx) break;}
	px=x-tx,py=y-ty;
	// cout<<px<<' '<<py<<'\n';
	ok=1;
	for(int i=1;ok&&i<=max(nb,nd);i++) for(int j=1;ok&&j<=max(mb,md);j++)
	{
		int ti=i+px,tj=j+py;
		int dx=(ti>=1&&ti<=nd&&tj>=1&&tj<=md?d[ti][tj]:0);
		if(dx!=b[i][j]) ok=0;
	}
	if(ok){cout<<"YES\n"<<py-dtl+dy<<' '<<px+dx;return 0;}
	//只有 b,c 第一行对齐
	fbc();
	x=0,y=0;
	for(int i=1;i<=nd;i++){for(int j=1;j<=md;j++) if(d[i][j]){x=i,y=j;break;}if(x) break;}
	tx=0,ty=0;
	for(int i=1;i<=na;i++){for(int j=1;j<=ma;j++) if(a[i][j]){tx=i,ty=j;break;}if(tx) break;}
	px=x-tx,py=y-ty;
	ok=1;
	for(int i=1;ok&&i<=max(na,nd);i++) for(int j=1;ok&&j<=max(ma,md);j++)
	{
		int ti=i+px,tj=j+py;
		int dx=(ti>=1&&ti<=nd&&tj>=1&&tj<=md?d[ti][tj]:0);
		if(dx!=a[i][j]) ok=0;
	}
	if(ok){cout<<"YES\n"<<-py+dtl+dy<<' '<<-px+dx;return 0;}
	cout<<"NO";
	return 0;
}
```
:::

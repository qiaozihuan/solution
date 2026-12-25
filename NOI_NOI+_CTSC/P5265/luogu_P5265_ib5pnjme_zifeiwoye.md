这里也有一道多项式全家桶的一部分。

给定 $F$ 求：

$$
G(x)\equiv\arcsin F(x)\pmod{x^n}
$$

按照套路，对 $\arcsin$ 求导：

由于：$\arcsin' x=\frac{1}{\sqrt{1-x^2}}$ 由链式法则：

$$
(\arcsin F(x))'\equiv\frac{F'(x)}{\sqrt{1-F^2(x)}}\pmod{x^n}
$$

再积分回去：

$$
G(x)\equiv\int \frac{F'(x)}{\sqrt{1-F^2(x)}}\pmod{x^n}
$$

类似的有 $\arccos F(x)$：

$$
G(x)\equiv\arccos F(x)\pmod{x^n}\\
(\arccos F(x))'\equiv-\frac{F'(x)}{\sqrt{1-F^2(x)}}\pmod{x^n}\\
G(x)\equiv-\int \frac{F'(x)}{\sqrt{1-F^2(x)}}\pmod{x^n}
$$

有 $\arctan F(x)$：

$$
G(x)\equiv\arctan F(x)\pmod{x^n}\\
(\arctan F(x))'\equiv\frac{F'(x)}{1+F^2(x)}\pmod{x^n}\\
G(x)\equiv\int \frac{F'(x)}{1+F^2(x)}\pmod{x^n}
$$

这些式子只需要多项式开根，多项式求导、积分和多项式求逆就可以解决。

:::success[code]
```cpp
#include<bits/stdc++.h>
using namespace std;

#ifdef ONLINE_JUDGE
#define inline __attribute__((always_inline)) inline
#define debug(x)
#else
#define debug(x) cerr<<#x<<" = "<<x<<"\n";
#endif
#define ll long long
#define PII pair<int,int>
#define PLL pair<ll,ll>
#define vct vector
#define pb push_back 
#define int long long

const int MOD=998244353,N=1<<21,G=3,I=911660635;

int qpow(int a,int b)
{
	int res=1;
	while(b)
	{
		if(b&1)
		{
			res=res*a%MOD;
		}
		a=a*a%MOD;
		b>>=1;
	}
	return res;
}

namespace Cipolla
{
	int p,w;
	struct comp
	{
		int a,b;
		bool operator==(const comp&y)const
		{
			return a==y.a&&b==y.b;
		}
		comp operator*(const comp&y)const
		{
			return {(a*y.a+w*b%p*y.b)%p,(a*y.b+b*y.a)%p};
		}
	};
	comp _qpow(comp a,int b)
	{
		comp res={1,0};
		while(b)
		{
			if(b&1)
			{
				res=res*a;
			}
			a=a*a;
			b>>=1;
		}
		return res;
	}
	mt19937 rng(time(0));
	int cipolla(int a,int _p=MOD)
	{
		p=_p;
		if(a==0)
		{
			return 0;
		}
		else if(qpow(a,(p-1)/2)==p-1)
		{
			return -1;
		}
		else
		{
			int r;
			for(r=rng()%p;;r=rng()%p)
			{
				if(qpow((r*r-a+p)%p,(p-1)/2)==p-1)
				{
					break;
				}
			}
			w=(r*r-a+p)%p;
			return _qpow({r,1},(p+1)/2).a;
		}
	}
}

namespace N_rest
{
	const int INF=0x3f3f3f3f;
	unordered_map<int,int> mp;
	int qpow(int a,int b,int mod)
	{
		int res=1;
		while(b)
		{
			if(b&1)
			{
				res=res*a%mod;
			}
			a=a*a%mod;
			b>>=1;
		}
		return res;
	}
	int exgcd(int a,int b,int&x,int&y)
	{
		if(b==0)
		{
			x=1,y=0;
			return a;
		}
		int xx,yy;
		int d=exgcd(b,a%b,xx,yy);
		x=yy,y=xx-a/b*yy;
		return d;
	}
	int inv(int a,int p)
	{
		int x,y;
		exgcd(a,p,x,y);
		if(x<0)
		{
			x+=p;
		}
		return x;
	}
	int bsgs(int a,int b,int p)
	{
		if(b==1||p==1)
		{
			return 0;
		}
		mp.clear();
		int ms=sqrt(p)+1,now=1;
		for(int i=0;i<ms;i++)
		{
			mp[1ll*b*now%p]=i;
			now=1ll*now*a%p;
		}
		int x=now;
		now=1;
		for(int i=1;i<=ms;i++)
		{
			now=1ll*now*x%p;
			if(mp.find(now)!=mp.end())
			{
				return i*ms-mp[now];
			}
		}
		return -1;
	}
	PII _bsgs(int x,int pk)
	{
		x%=pk;
		int x1=bsgs(5,x,pk);
		if(x1!=-1)
		{
			return {0,x1};
		}
		x1=bsgs(5,(pk-x)%pk,pk);
		return {1,x1};
	}
	void getp(int n,vct<PII>&v)
	{
		for(int i=2;i*i<=n;i++)
		{
			if(n%i==0)
			{
				int num=0;
				while(n%i==0)
				{
					n/=i;
					num++;
				}
				v.pb({i,num});
			}
		}
		if(n>1)
		{
			v.pb({n,1});
		}
	}
	int getg(int p,int phi)
	{
		vct<PII>v;
		getp(phi,v);
		for(int g=1;;g++)
		{
			if(__gcd(g,p)!=1)
			{
				continue;
			}
			bool f=1;
			for(auto t:v)
			{
				if(qpow(g,phi/t.first,p)==1)
				{
					f=0;
					break;
				}
			}
			if(f)
			{
				return g;
			}
		}
		return -1;
	}
	vct<int>solgc(int a,int b,int p)
	{
		if(!a)
		{
			if(b)
			{
				return {};
			}
			vct<int> ans;
			for(int i=0;i<p;i++)
			{
				ans.pb(i);
			}
			return ans;
		}
		int x,y;
		int d=exgcd(a,p,x,y);
		if(b%d!=0)
		{
			return {};
		}
		int x0=1ll*x*(b/d)%(p/d);
		if(x0<0)
		{
			x0+=p/d;
		}
		vct<int> ans;
		for(int i=0;i<d;i++)
		{
			ans.pb(x0+i*(p/d));
		}
		return ans;
	}
	vct<int>get(int a,int b,int p,int k,bool f=0)
	{
		if(p==2&&k>2)
		{
			int pk=qpow(p,k,INF),pk2=qpow(p,k-2,INF);
			PII t=_bsgs(b,pk);
			int y0=t.first,y1=t.second;
			vct<int> x0=solgc(a&1,y0,2),x1=solgc(a%pk2,y1,pk2);
			if(x0.empty()||x1.empty())
			{
				return {};
			}
			if(f)
			{
				return {f};
			}
			vct<int> ans;
			for(auto v0:x0)
			{
				for(auto v1:x1)
				{
					int now=qpow(5,v1,pk);
					if(v0)
					{
						now=(pk-now)%pk;
					}
					ans.pb(now);
				}
			}
			return ans;
		}
		int phi=(p-1)*qpow(p,k-1,INF),d=__gcd(a,phi);
		int pk=qpow(p,k,INF),g=getg(pk,phi);
		b=bsgs(g,b,pk);
		if(b%d==0)
		{
			if(f)
			{
				return {f};
			}
			vct<int> ans;
			int now=1ll*b/d*inv(a/d,phi/d)%(phi/d);
			for(int i=0;i<d;i++)
			{
				ans.pb(qpow(g,now+i*(phi/d),pk));
			}
			return ans;
		}
		return {};
	}
	vct<int>solvep(int p,int k,int a,int b,bool f=0)
	{
		if(__gcd(b,p)==1)
		{
			return get(a,b,p,k,f);
		}
		int pk=qpow(p,k,INF);
		if(b%pk==0)
		{
			if(f)
			{
				return {f};
			}
			vct<int> ans;
			int now=qpow(p,(k+a-1)/a,INF);
			int lim=qpow(p,k-(k+a-1)/a,INF);
			for(int i=0;i<lim;i++)
			{
				ans.pb(i*now);
			}
			return ans;
		}
		int vpb=0;
		while(b%p==0)
		{
			b/=p;
			vpb++;
		}
		if(vpb%a!=0)
		{
			return {};
		}
		vct<int> ans;
		auto v=get(a,b,p,k-vpb,f);
		if(v.empty())
		{
			return {};
		}
		if(f)
		{
			return {f};
		}
		int now=qpow(p,vpb/a,INF);
		int lim=qpow(p,vpb-vpb/a,INF);
		int mul=qpow(p,k-vpb,INF);
		for(auto val:v)
		{
			for(int i=0;i<lim;i++)
			{
				ans.pb(now*(i*mul+val));
			}
		}
		return ans;
	}
	int crt(int a,int m1,int b,int m2)
	{
		int mod=m1*m2;
		return ((b%m2-a%m2+m2)%m2*inv(m1,m2)%m2*m1%mod+a)%mod;
	}
	int N_solve(int k,int n,int m=MOD)
	{
		vct<PII>v;
		getp(m,v);
		int now=1;
		vct<int> ans;
		for(auto t:v)
		{
			auto e=solvep(t.first,t.second,n,k,1);
			if(e.empty())
			{
				return -1;
			}
		}
		for(auto t:v)
		{
			auto e=solvep(t.first,t.second,n,k);
			if(e.empty())
			{
				return -1;
			}
			int pk=qpow(t.first,t.second,INF);
			if(ans.empty())
			{
				ans=e;
			}
			else
			{
				auto p=ans;
				ans.clear();
				for(auto val1:p)
				{
					for(auto val2:e)
					{
						ans.pb(crt(val1,now,val2,pk));
					}
				}
			}
			now*=pk;
		}
		sort(ans.begin(),ans.end());
		return ans[0];
	}
}

namespace Poly
{
	#define cipolla Cipolla::cipolla
	#define nsolve N_rest::N_solve
	int r[N];
	void init(int n)
	{
		for(int i=0;i<n;i++)
		{
			r[i]=(i&1)*(n>>1)+(r[i>>1]>>1);
		}
	}
	void ntt(vct<int>&a,int len,int opt)
	{
		for(int i=0;i<len;i++)
		{
			if(r[i]>i)
			{
				swap(a[r[i]],a[i]);
			}
		}
		for(int m=2;m<=len;m<<=1)
		{
			int k=m>>1,gn=qpow(G,(MOD-1)/m);
			for(int i=0;i<len;i+=m)
			{
				int g=1;
				for(int j=0;j<k;j++,g=g*gn%MOD)
				{
					int u=a[i+j],v=a[i+j+k]*g%MOD;
					int sum=u+v;
					if(sum>=MOD)
					{
						sum-=MOD;
					}
					int dif=u-v;
					if(dif<0)
					{
						dif+=MOD;
					}
					a[i+j]=sum;
					a[i+j+k]=dif;
				}
			}
		}
		if(opt==-1)
		{
			reverse(a.begin()+1,a.begin()+len);
			int inv=qpow(len,MOD-2);
			for(int i=0;i<len;i++)
			{
				a[i]=a[i]*inv%MOD;
			}
		}
	}
	struct poly
	{
		int len;
		vct<int>a;
		void read(int n)
		{
			len=n;
			a.resize(n+1);
			for(int i=0;i<=n;i++)
			{
				cin>>a[i];
			}
		}
		void read()
		{
			int n;
			cin>>n;
			read(n-1);
		}
		void write(int siz=-1,char end=' ')
		{
			if(siz==-1)
			{
				siz=len;
			}
			for(int i=0;i<=siz;i++)
			{
				cout<<a[i]<<' ';
			}
			cout<<end;
		}
		poly copy()const
		{
			poly res;
			res.a=a,res.len=len;
			return res;
		}
		poly rev()const
		{
			poly res=copy();
			reverse(res.a.begin(),res.a.end());
			return res;
		}
		poly add(const poly&b)const
		{
			poly res=copy();
			res.len=max(len,b.len),res.a.resize(res.len+1);
			for(int i=0;i<=b.len;i++)
			{
				res.a[i]=(res.a[i]+b.a[i])%MOD;
			}
			return res;
		}
		poly del(const poly&b)const
		{
			poly res=copy();
			res.len=max(len,b.len),res.a.resize(res.len+1);
			for(int i=0;i<=b.len;i++)
			{
				res.a[i]=(res.a[i]-b.a[i]+MOD)%MOD;
			}
			return res;
		}
		poly neg()const
		{
			poly res;
			res.len=len,res.a=a;
			for(int&i:res.a)
			{
				i=i?MOD-i:i;
			}
			return res;
		}
		poly mul(const poly&b)const
		{
			poly res;
			int lim=1;
			while(lim<(len+b.len+1))
			{
				lim<<=1;
			}
			vct<int>fa=a,fb=b.a;
			fa.resize(lim);
			fb.resize(lim);
			init(lim);
			ntt(fa,lim,1);
			ntt(fb,lim,1);
			for(int i=0;i<lim;i++)
			{
				fa[i]=fa[i]*fb[i]%MOD;
			}
			ntt(fa,lim,-1);
			res.len=len+b.len;
			res.a.resize(res.len+1);
			for(int i=0;i<=res.len;i++)
			{
				res.a[i]=fa[i];
			}
			return res;
		}
		poly operator+(const poly&b)const
		{
			return add(b);
		}
		poly operator-(const poly&b)const
		{
			return del(b);
		}
		poly operator*(const poly&b)const
		{
			return mul(b);
		}
		poly operator+(const int&b)const
		{
			poly res=copy();
			if(res.a.size()==0)
			{
				res.len=1,res.a={b};
				return res;
			}
			res.a[0]=(res.a[0]+b)%MOD;
			return res;
		}
		poly operator-(const int&b)const
		{
			poly res=copy();
			if(res.a.size()==0)
			{
				res.len=1,res.a={MOD-b};
				return res;
			}
			res.a[0]=(res.a[0]-b+MOD)%MOD;
			return res;
		}
		poly operator*(const int&b)const
		{
			poly res=copy();
			for(int&i:res.a)
			{
				i=i*b%MOD;
			}
			return res;
		}
		poly operator/(const int&b)const
		{
			poly res=copy();
			int inv=qpow(b,MOD-2);
			for(int&i:res.a)
			{
				i=i*inv%MOD;
			}
			return res;
		}
		poly&operator+=(const poly&b)
		{
			*this=*this+b;
			return*this;
		}
		poly&operator-=(const poly&b)
		{
			*this=*this-b;
			return*this;
		}
		poly&operator*=(const poly&b)
		{
			*this=*this*b;
			return*this;
		}
		poly inv(int n)
		{
			poly g;
			int m=1;
			g.len=0,g.a.resize(1);
			g.a[0]=qpow(a[0],MOD-2);
			while(m<n)
			{
				int m2=min(m<<1,n);
				poly fcut,t;
				fcut.len=m2-1,fcut.a.resize(m2);
				for(int i=0;i<m2;i++)
				{
					fcut.a[i]=(i<a.size()?a[i]:0);
				}
				poly gext=g;
				gext.len=m2-1,gext.a.resize(m2);
				poly fg=fcut*gext,tw;
				fg.len=m2-1,fg.a.resize(m2);
				t.len=m2-1,t.a.resize(m2);
				tw.len=0,tw.a={2};
				t=tw-fg;
				poly gnew=gext*t;
				gnew.len=m2-1,gnew.a.resize(m2);
				g=gnew,m=m2;
			}
			return g;
		}
		poly derivative()
		{
			poly res;
			if(len==0)
			{
				res.len=0,res.a.pb(0);
				return res;
			}
			res.len=len-1,res.a.resize(len+1);
			for(int i=1;i<=len;i++)
			{
				res.a[i-1]=a[i]*i%MOD;
			}
			return res;
		}
		poly integrate()
		{
			poly res;
			res.len=len+1,res.a.resize(len+2),res.a[0]=0;
			for(int i=0;i<=len;i++)
			{
				res.a[i+1]=a[i]*qpow(i+1,MOD-2)%MOD;
			}
			return res;
		}
		poly ln(int n)
		{
			poly f=derivative(),g=inv(n),h=f*g;
			h.len=n-2;
			return h.integrate();
		}
		poly exp(int n)
		{
			poly g;
			int m = 1;
			g.len = 0,g.a={1};
			while(m<n)
			{
				int m2=min(m<<1,n);
				poly fcut;
				fcut.len=m2-1,fcut.a.resize(m2);
				for(int i=0;i<m2;i++)
				{
					fcut.a[i]=(i<a.size()?a[i]:0);
				}
				poly gext=g;
				gext.len=m2-1,gext.a.resize(m2);
				poly lng=gext.ln(m2);
				lng.len=m2-1,lng.a.resize(m2);
				poly on;
				on.len=0,on.a={1};
				poly t=on+fcut-lng;
				t.len=m2-1,t.a.resize(m2);
				poly gnew=gext*t;
				gnew.len=m2-1,gnew.a.resize(m2);
				g=gnew,m=m2;
			}
			g.len=n-1,g.a.resize(n);
			return g;
		}
		poly pow(int k,int siz=-1)
		{
			if(siz==-1)
			{
				siz=len+1;
			}
			if(k==0)
			{
				poly res;
				res.len=siz-1,res.a.resize(siz),res.a[0]=1;
				return res;
			}
			int fst=0;
			while(fst<a.size()&&a[fst]==0)
			{
				fst++;
			}
			if(fst==a.size())
			{
				poly res;
				res.len=siz-1,res.a.resize(siz);
				return res;
			}
			return (copy().ln(siz)*k).exp(siz);
		}
		poly expow(string s,int siz=-1)
		{
			if(siz==-1)
			{
				siz=len+1;
			}
			bool flg=1;
			for(char c:s)
			{
				if(c!='0')
				{
					flg=0;
					break;
				}
			}
			if(flg)
			{
				poly res;
				res.len=siz-1,res.a.resize(siz),res.a[0]=1;
				return res;
			}
			int km=0,kp=0;
			for(char c:s)
			{
				km=(km*10+c-'0')%MOD;
				kp=(kp*10+c-'0')%(MOD-1);
			}
			int pos=0;
			while(pos<s.size()&&s[pos]=='0')
			{
				pos++;
			}
			if(pos==s.size())
			{
				s="0";
			}
			else
			{
				s=s.substr(pos);
			}
			int k;
			if(s.size()>6)
			{
				flg=1,k=1e18;
			}
			else
			{
				k=stoll(s);
			}
			int fst=0;
			while(fst<a.size()&&a[fst]==0)
			{
				fst++;
			}
			if(fst==a.size())
			{
				poly res;
				res.len=siz-1,res.a.resize(siz);
				return res;
			}
			int fnt=0;
			if(fst>0)
			{
				if(flg||fst>(siz-1)/k)
				{
					poly res;
					res.len=siz-1,res.a.assign(siz,0);
					return res;
				}
				fnt=fst*k;
			}
			int inv=qpow(a[fst],MOD-2),ap=qpow(a[fst],kp);
			poly h;
			h.len=siz-fnt-1,h.a.resize(siz-fnt);
			for(int i=0;i<siz-fnt;i++)
			{
				int idx=fst+i,cf=0;
				if(idx<a.size())
				{
					cf=a[idx];
				}
				h.a[i]=cf*inv%MOD;
			}
			poly g=(h.ln(siz-fnt)*km).exp(siz-fnt),res;
			res.len=siz-1,res.a.assign(siz,0);
			for(int i=0;i<siz-fnt;i++)
			{
				res.a[i+fnt]=g.a[i]*ap%MOD;
			}
			return res;
		}
		poly sqrt(int k,int siz=-1)
		{
			return pow(qpow(k,MOD-2),siz);
		}
		poly exsqrt(int k,int siz=-1)
		{
			int _a=nsolve(a[0],k);
			return ((copy()/a[0]).sqrt(k,siz))*_a;
		}
		poly div(const poly&b)const
		{
			poly fr=rev(),qri=b.rev().inv(len-b.len+1);
			poly res=fr*qri;
			res.len=len-b.len,res.a.resize(len-b.len+1);
			return res.rev();
		}
		poly modu(const poly&b)const
		{
			poly g=div(b),res=copy()-g*b;
			res.len=b.len-1,res.a.resize(b.len);
			return res;
		}
		poly operator/(const poly&b)const
		{
			return div(b);
		}
		poly operator%(const poly&b)const
		{
			return modu(b);
		}
		poly&operator/=(const poly&b)
		{
			*this=*this/b;
			return *this;
		}
		poly&operator%=(const poly&b)
		{
			*this=*this%b;
			return *this;
		}
		poly sin()
		{
			poly g1=(copy()*I).exp(len+1),g2=(copy()*(MOD-I)).exp(len+1);
			return (g1-g2)/(2*I%MOD); 
		}
		poly cos()
		{
			poly g1=(copy()*I).exp(len+1),g2=(copy()*(MOD-I)).exp(len+1);
			return (g1+g2)/2; 
		}
		poly tan()
		{
			return sin()/cos();
		}
		poly arcsin()
		{
			return (derivative()*(((copy()*copy()).neg()+1).sqrt(2,len).inv(len))).integrate();
		}
		poly arccos()
		{
			return (derivative()*(((copy()*copy()).neg()+1).sqrt(2,len).inv(len))).integrate().neg();
		} 
		poly arctan()
		{
			return (derivative()*(((copy()*copy())+1).inv(len))).integrate();
		}
	};
}
using namespace Poly;

int n,typ;
poly a,res;

signed main()
{
	ios::sync_with_stdio(0);
	cin.tie(0);
	cout.tie(0);
	cin>>n>>typ;
	a.read(n-1);
	if(typ==0)
	{
		res=a.arcsin(); 
	}
	else
	{
		res=a.arctan();
	}
	res.write(n-1);
	return 0;
}
``````
:::

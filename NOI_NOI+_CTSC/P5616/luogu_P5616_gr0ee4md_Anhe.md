提供一种比较正常的写法。首先经典根号分治trick，因为一个数 $x$ 中大于 $\sqrt{x}$ 的质因子至多有 $1$ 个，所以对小于 $\sqrt{300}$ 的质因子状压，然后按照剩余的大质因子分类。

口算发现 $\sqrt{300}$ 以内的质数只有 $2,3,5,7,11,13,17$，它们的最大次数分别为 $8,5,3,2,2,2,2$，所以方案数只有 $17496$ 个。但是直接枚举 $n$ 个数是不行的，因为值域只有 $300$，所以记下来数 $i$ 一共出现了 $c_i$ 次，那么选它的贡献就会多出 $2^{c_i}-1$ 的系数。

先设 $p_i$ 表示第 $i$ 个数的大于 $\sqrt{300}$ 的质因子，没有则设为 $1$。设 $f_{i,s,0/1}$ 表示考虑到第 $i$ 种数，当前小于 $\sqrt{300}$ 的因子状态为 $s$，还没乘或已经乘上了 $p_i$ 的贡献，所得到的总贡献。按照 $p_i$ 排序，$p_i$ 相同的数会在一起转移，这样每次转移乘一下选或不选多出的贡献即可。

考虑如何记录状态，首先排除9维dp。我们需要对一个数组设定一个编码，类似进制位，设第 $i$ 个位置的值域上限为 $m_i$，那么令第 $i$ 位的位权为 $\prod_{j=1}^{i-1}(m_j+1)$。也就是说，对于一个状态数组 $a_n$，它的编码为：
$$\sum_{i=1}^{n}a_i\prod_{j=1}^{i-1}(m_j+1)$$

从低位向高位考虑，前面的若干位最大也会小于当前位的位权，这样编码是不重不漏的。这样直接状压dp就可以了，时间复杂度是 $O(300\times 17496\times 7)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
int read(){
	int s=0,f=1;char c=getchar();
	while(c<'0'||c>'9'){
		if(c=='-')f=-1;
		c=getchar();
	}
	while(c>='0'&&c<='9'){
		s=s*10+c-'0';
		c=getchar();
	}
	return s*f;
}

const int V=305;
const int N=20005;

int n,mod;
int p[10]={2,3,5,7,11,13,17};
int mct[10]={8,5,3,2,2,2,2};
int bs[10];
int b[305];
int f[N][2],g[N][2];
int a[N],mxp[N];
bool cmp(int x,int y){
	return mxp[x]<mxp[y];
}
int cp[N][10],bp[305][10];

void add(int &x,int y){x=(x+y)%mod;}
int qpow(int x,int y){
	int res=1;
	while(y){
		if(y&1)res=res*x%mod;
		y>>=1;
		x=x*x%mod;
	}
	return res;
}
pair<int,int> nxt(int x,int v){
	int res=x,val=1;
	for(int i=1;i<=7;i++){
		int t1=bp[v][i],t2=cp[x][i];
		if(t1>t2)
			res+=(t1-t2)*bs[i],
			val=val*qpow(p[i-1],t1-t2)%mod;
	}
	return {res,val};
}

signed main(){
	n=read(),mod=read();
	for(int i=1;i<=n;i++)
		b[read()]++;
	int lim=1;
	for(int i=0;i<7;i++)lim*=mct[i]+1;
	bs[1]=1;
	for(int i=2;i<=7;i++)
		bs[i]=bs[i-1]*(mct[i-2]+1);
	for(int s=0;s<lim;s++){
		int t=s;
		for(int j=1;j<=7;j++){
			cp[s][j]=t%(mct[j-1]+1);
			t/=(mct[j-1]+1);
		}
	}
	for(int i=1;i<=300;i++){
		a[i]=i;
		int t=i;
		for(int j=0;j<7;j++){
			int ct=0;
			while(t%p[j]==0)t/=p[j],ct++;
			bp[i][j+1]=ct;
		}
		mxp[i]=t;
	}
	std::sort(a+1,a+1+300,cmp);
	f[0][0]=1;
	for(int i=1;i<=300;i++){
		int v=a[i];int nu=1;
		if(mxp[v]!=mxp[a[i-1]]){
			for(int s=0;s<lim;s++){
				add(f[s][0],f[s][1]);
				f[s][1]=0;
			}
		}
		if(!b[v])continue;
		memcpy(g,f,sizeof(f));
		for(int j=1;j<=b[v];j++)add(nu,nu);
		nu--;if(nu<0)nu+=mod;
		for(int s=0;s<lim;s++){
			auto [t,val]=nxt(s,v);
			add(f[t][1],g[s][0]*nu%mod*val%mod*mxp[v]%mod);
			add(f[t][1],g[s][1]*nu%mod*val%mod);
		}
	}
	int ans=0;
	for(int s=0;s<lim;s++)
		add(ans,f[s][0]+f[s][1]);
	printf("%lld\n",ans);

	return 0;
}
```

# Solution

这个东西看起来就很像烷烃计数，尝试用类似的手段解决它。

~~PS：这一句话有若干个语法错误，但是在 5 秒之内审核通过了……管理员审核金钩题解都不看具体内容的吗~~

首先设，$f_{i,0/1/2}$ 表示大小为 $i$ 的“基”（也就是根节点外面连了一条边），根节点颜色为红、蓝、黄的方案数。

同时维护辅助数组 $g_{i,0/1/2/3}$ 表示用当前求出来的 $f$，做背包得到的数组。红色用 $g$ 转移，蓝黄直接枚举子树大小。$g$ 本身的转移是简单的，因为 $3$ 以内的划分本来就没那么多，可以直接枚举对不对。

再对树的形态分类讨论。

一种是 $2 \mid n$ 时，存在平分边。

另一种是平凡的单重心。

复杂度 $O(n^2)$。代码写成了一坨。

```cpp
#include<bits/stdc++.h>
#define int long long
#define ffor(i,a,b) for(int i=(a);i<=(b);i++)
#define roff(i,a,b) for(int i=(a);i>=(b);i--)
using namespace std;
const int MAXN=3000+10;
int n,p,f[MAXN][4],g[MAXN][5],s[MAXN],_2,_3;
int qpow(int base,int p,int MOD) {
	int ans=1;
	while(p) {
		if(p&1) ans=ans*base%MOD;
		base=base*base%MOD,p>>=1;
	}
	return ans;
}
#define MOD p
void insert(int s) {
	int cnt=(f[s][0]+f[s][1]+f[s][2])%MOD;
	roff(i,n,0) {
		if(i>=s) ffor(j,1,3) g[i][j]=(g[i][j]+g[i-s][j-1]*cnt)%MOD;
		if(i>=s+s) {
			int mul=cnt*(cnt+1)%MOD*_2%MOD;
			ffor(j,2,3) g[i][j]=(g[i][j]+g[i-s*2][j-2]*mul)%MOD;	
		}
		if(i==s+s+s) g[i][3]=(g[i][3]+cnt+cnt*(cnt-1)%MOD+cnt*(cnt-1)%MOD*(cnt-2)%MOD*_2%MOD*_3)%MOD;
	}
	return ;
}
void Insert(int s) {
	
	int cnt=(f[s][0]+f[s][1]+f[s][2])%MOD;
	roff(i,n,0) {
		if(i>=s) ffor(j,1,4) g[i][j]=(g[i][j]+g[i-s][j-1]*cnt)%MOD;
		if(i>=s*2) {
			int mul=cnt*(cnt+1)%MOD*_2%MOD;
			ffor(j,2,4) g[i][j]=(g[i][j]+g[i-s*2][j-2]*mul)%MOD;	
		}
		if(i>=s*3) {
			int mul=(cnt+cnt*(cnt-1)%MOD+cnt*(cnt-1)%MOD*(cnt-2)%MOD*_2%MOD*_3)%MOD;
			ffor(j,3,4) g[i][j]=(g[i][j]+g[i-s*3][j-3]*mul)%MOD;
		}
		if(i==s*4) {
			int mul=_2*_2%MOD*_2%MOD*_3%MOD*cnt%MOD*(cnt-1)%MOD*(cnt-2)%MOD*(cnt-3)%MOD;
			mul=(mul+cnt)%MOD;
			mul=(mul+cnt*(cnt-1)%MOD*(1+_2))%MOD;
			mul=(mul+cnt*(cnt-1)%MOD*(cnt-2)%MOD*_2)%MOD;
			g[i][4]=(g[i][4]+mul)%MOD;
		}
	}
	return ;
}
signed main() {
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
	cin>>n>>p,_2=qpow(2,p-2,p),_3=qpow(3,p-2,p);
	g[0][0]=1,f[1][0]=f[1][1]=f[1][2]=1,s[1]=3;
	insert(1);
	ffor(i,2,n) {
		f[i][0]=(g[i-1][3]+g[i-1][2]+g[i-1][1]+g[i-1][0])%MOD;	
		f[i][1]=(f[i][0]-g[i-1][3])%MOD;
		f[i][2]=(f[i-1][0]+f[i-1][1])%MOD;
		ffor(j,1,i-2) if(i-1-j>j) {
			int s1=(f[j][0]+f[j][1])%MOD,s2=(f[i-1-j][0]+f[i-1-j][1])%MOD;
			f[i][2]=(f[i][2]+s1*s2)%MOD;
		}
		if(i%2==1) {
			int s=(f[i/2][0]+f[i/2][1])%MOD;
			f[i][2]=(f[i][2]+s*(s+1)%MOD*_2)%MOD;
		}
		s[i]=(f[i][0]+f[i][1]+f[i][2])%MOD,insert(i);
	}
	int ans=0;
	if(n%2==0) {
		ans=(ans+f[n/2][0]*f[n/2][1])%MOD;
		ans=(ans+f[n/2][0]*f[n/2][2])%MOD;
		ans=(ans+f[n/2][1]*f[n/2][2])%MOD;
		ans=(ans+f[n/2][0]*(f[n/2][0]+1)%MOD*_2)%MOD;
		ans=(ans+f[n/2][1]*(f[n/2][1]+1)%MOD*_2)%MOD;
	}
	memset(g,0,sizeof(g)),g[0][0]=1;
	ffor(i,1,(n-1)/2) Insert(i);
	ans=(ans+g[n-1][1]*2+g[n-1][2]*2+g[n-1][3]*2+g[n-1][4])%MOD;
	memset(g,0,sizeof(g)),g[0][0]=1;
	ffor(i,1,n) f[i][2]=0;
	ffor(i,1,(n-1)/2) insert(i);
	ans=(ans+g[n-1][1]+g[n-1][2]+g[n-1][3])%MOD;
	cout<<(ans%MOD+MOD)%MOD;
	return 0;
}
```

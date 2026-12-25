考虑这个操作是在干什么，发现本质上就是选了一个区间 $[l,r]$ 和一个数 $x$，然后把 $[l,x)$ 从左往右操作，把 $(x,r]$ 从右往左操作，最后 $[l,r]$ 中除了 $x$ 的数都归为 $0$。那么全部操作就是把这个序列分成若干个区间，然后每个区间合并到某一个位置上。那我们先处理出 $r_i$ 表示从 $i$ 开始往右操作第一个 $j$ 满足对 $[i,j]$ 操作完后 $a_j>a_{j+1}$ 的地方，或者操作完 $[i,j]$ 使得 $a_j=0$ 的地方，$l_i$ 类似，只是换成从 $i$ 开始往左操作，那么一个区间 $[x,y]$ 能合并到的位置就是 $[l_y,r_x]$。再观察一下合并到的位置有什么性质：显然区间 $[x,y]$ 中与合并到的位置 $z$ 同奇偶的位置对 $a_z$ 的贡献是正的，不同奇偶的位置对 $a_z$ 的贡献是负的，那么也就是说 $[x,y]$ 中与 $z$ 同奇偶的位置的和需要 $\ge$ 与 $z$ 不同奇偶的位置的和。不难发现以上两个条件就是充要的。**为什么这样是不重不漏的？因为如果我们将一段数从一个区间移动到另一个区间，而选取的位置和位置上的数不变，那么这一段数奇数位置上的和就必然等于偶数位置上的和，而考虑我们的 $l_i$ 与 $r_i$ 的定义，可以发现这种情况是不存在的。**

两问都可以使用 dp。记 $f_i$ 表示对于 $[1,i]$ 第一问的答案，$g_i$ 表示对于 $[1,i]$ 第二问的答案，那么转移就是枚举 $j$ 表示上一个区间的终点，然后这一个区间是 $[j+1,i]$，如果暴力枚举合并到的位置可以做到 $\mathcal O(n^3)$，优化非常简单，对于第一问直接预处理区间最小值，第二问预处理前缀逆元和即可。时间复杂度 $\mathcal O(n^2)$。

```cpp
#include<bits/stdc++.h>
#define mod 1000000007
#define int long long
using namespace std;
int t,n,a[5005],b[5005],c[5005],f[5005],f1[5005][5005],f2[5005][5005],r[5005],l[5005],g[5005],s1[5005],s2[5005],s3[5005],s4[5005],s5[5005],s6[5005],inv[5005],inv2[5005];
int ksm(int a,int b){
	int res=1;
	while(b){
		if(b&1)res=res*a%mod;
		a=a*a%mod,b>>=1;
	}
	return res;
}
signed main(){
	ios::sync_with_stdio(0),cin.tie(0),cout.tie(0);
	cin>>t>>t;
	while(t--){
		cin>>n,s4[0]=inv2[0]=1;
		for(int i=1;i<=n;i++)cin>>a[i];
		for(int i=1;i<=n;i++)cin>>b[i],s3[i]=s3[i-1]+b[i];
		for(int i=1;i<=n;i++)cin>>c[i],s4[i]=s4[i-1]*c[i]%mod,inv[i]=ksm(c[i],mod-2),inv2[i]=ksm(s4[i],mod-2);
		for(int i=1;i<=n;i++)s1[i]=s1[i-1]+(i%2==1)*a[i];
		for(int i=1;i<=n;i++)s2[i]=s2[i-1]+(i%2==0)*a[i];
		for(int i=1;i<=n;i++)s5[i]=(s5[i-1]+(i%2==1)*inv[i])%mod;
		for(int i=1;i<=n;i++)s6[i]=(s6[i-1]+(i%2==0)*inv[i])%mod;
		memset(f,-0x3f,sizeof f),memset(g,0,sizeof g),f[0]=0,g[0]=1;
		for(int i=1;i<=n;i++){
			int now=a[i];r[i]=l[i]=i;
			for(int j=i+1;j<=n;j++){
				if(now>a[j])break;
				now=a[j]-now,r[i]=j;
				if(now==0)break;
			}
			now=a[i];
			for(int j=i-1;j;j--){
				if(now>a[j])break;
				now=a[j]-now,l[i]=j;
				if(now==0)break;
			}
		}
		for(int i=1;i<=n;i++)f1[i][i-1]=f2[i][i-1]=1e18;
		for(int i=1;i<=n;i++)for(int j=i;j<=n;j++){
			f1[i][j]=f1[i][j-1],f2[i][j]=f2[i][j-1];
			if(j&1)f1[i][j]=min(f1[i][j],b[j]);
			else f2[i][j]=min(f2[i][j],b[j]);
		}
		for(int i=1;i<=n;i++)for(int j=0;j<i;j++){
			int x=max(l[i],j),y=min(r[j+1],i),p=s1[i]-s1[j],q=s2[i]-s2[j];
			if(p>q){
				if(x<=y)f[i]=max(f[i],f[j]+s3[i]-s3[j]-f1[x][y]),g[i]=(g[i]+g[j]*s4[i]%mod*inv2[j]%mod*(s5[y]-s5[x-1]+mod))%mod;
			}
			else if(p<q){
				if(x<=y)f[i]=max(f[i],f[j]+s3[i]-s3[j]-f2[x][y]),g[i]=(g[i]+g[j]*s4[i]%mod*inv2[j]%mod*(s6[y]-s6[x-1]+mod))%mod;
			}
			else if(x<=y)f[i]=max(f[i],f[j]+s3[i]-s3[j]),g[i]=(g[i]+g[j]*s4[i]%mod*inv2[j])%mod;
		}
		cout<<f[n]<<" "<<g[n]<<"\n";
	}
}
```

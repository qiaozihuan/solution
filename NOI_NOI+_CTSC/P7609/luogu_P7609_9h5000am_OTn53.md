首先容易发现，他们在玩的就是 NIM 游戏。

那么实际上就是要数满足条件且异或和不为 $0$ 的个数。

考虑正难则反，计算总数减去异或和为 $0$ 的数。

总数直接容斥一下即可，钦定若干个点超过 $a_i$。

$$\sum_{S} (-1)^{|S|} {n - \sum_{i\in s} (a_i+1) +m-1\choose m-1}$$

直接 $O(2^m m)$ 计算即可。

考虑计算后一部分。

设 $f_{i,S,j}$ 表示计算了 $i$ 个高位，$m$ 个数是否顶着高位的状态为 $S$，而且低位进位了 $j$（上一位 $m$ 个数的总和对这一位的贡献）。

那么显然 $f_{60,2^m-1,0}=1$。

转移的话直接枚举这一位会是什么数（注意 $1$ 的个数要为偶数使得异或和为 $0$）就是 $O(4^m m \log n)$，显然无法通过。

但是我们发现，这一位顶着高位的转态肯定是上一位子集，那么考虑枚举子集，然后找到能填 $1$ 的位置，组合数计算一下即可。

```
#include<bits/stdc++.h>
#define int long long
#define double long double
using namespace std;
inline int read(){
	char c=getchar();
	int f=1,ans=0;
	while(c<48||c>57) f=(c==45?f=-1:1),c=getchar();
	while(c>=48&&c<=57) ans=(ans<<1)+(ans<<3)+(c^48),c=getchar();
	return ans*f;
}
const int mod=998244353;
inline void add(int &x,int y){x=(x+y)%mod;}
void exgcd(int a,int b,int &x,int &y){if (b==0) x=1,y=0;else exgcd(b,a%b,y,x),y-=a/b*x;}
inline int inv(int a){int x,y;exgcd(a,mod,x,y);return (x%mod+mod)%mod;}
int n,m,a[20],f[62][1<<10][15],c[20][20];
vector<int>tmp[1<<10];
main(){
	n=read(),m=read();
	for (int i=1;i<=m;i++) a[i]=read();
	c[0][0]=1;for (int i=1;i<=m;i++){c[i][0]=1;for (int j=1;j<=i;j++) c[i][j]=(c[i-1][j]+c[i-1][j-1])%mod;}
	for (int i=0;i<(1<<m);i++) for (int j=i;;j=(j-1)&i){tmp[i].push_back(j);if (j==0) break;}
	int ans=0;
	f[60][(1<<m)-1][0]=1;
	for (int i=59;i>=0;i--) for (int s1=0;s1<(1<<m);s1++) for (auto s2:tmp[s1]){
		bool flag=0;
		for (int k=0;k<m;k++) if (((s1>>k)&1)&&((a[k+1]>>i)&1^1)&&((s2>>k)&1^1)) flag=1;
		if (flag) continue;
		int sum1=0,sum2=0;
		for (int k=0;k<m;k++) if (((s1>>k)&1^1)||(((s1>>k)&1)&&((s2>>k)&1)&&((a[k+1]>>i)&1))) sum1++;
		for (int k=0;k<m;k++) if (((s1>>k)&1)&&((s2>>k)&1)&&((a[k+1]>>i)&1)) sum2++;
		int tmp=sum2;sum1-=sum2,sum2&=1;
		while(sum2<=sum1){
			for (int j=0;j<=m;j++){
				int cnt=sum2+tmp+j;
				if ((cnt&1)^((n>>i)&1)^1) add(f[i][s2][j],f[i+1][s1][cnt>>1]*c[sum1][sum2]%mod);
			}
			sum2+=2;
		}
	}  
	for (int i=0;i<(1<<m);i++) add(ans,f[0][i][0]);
	ans=(mod-ans)%mod;
	for (int i=0;i<(1<<m);i++){
		int cnt=n;
		for (int j=0;j<m;j++) if ((i>>j)&1) cnt-=a[j+1]+1;
		int x=cnt+m-1,y=m-1,sum=1;
		if (x<=0) sum=0;else for (int i=1;i<=y;i++) sum=(__int128)sum*(x-i+1)%mod*inv(i)%mod;
		if (__builtin_popcount(i)&1) add(ans,mod-sum);else add(ans,sum);
	}
	cout <<ans;
    return 0;
}
```

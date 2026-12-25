只能说 DP 水平至少比上个赛季强了一点，至少看出来怎么做了，但还是写假了很多回。

## 做法：

首先是 Trick：$(x \oplus y) \le (x \oplus k) +(k \oplus y)$。

于是操作时直接将操作的数变成相邻的数中的任意一个一定不劣。因此操作可以是看作删除了一个数。

接下来 DP，状态是简单的：$f_i$ 表示处理了前 $i$ 个且第 $i$ 个必须选的最小代价。

令 $f_0=x_0=x_{n+1}=0$ 为边界就可以开始 DP 了，DP 到 $f_{n+1}$ 即为答案。

朴素转移是简单的：$f_i = \min_{j=0}^{i-1}(f_j + (x_i \oplus x_j) +(i-j-1) C)$，含义就是考虑删除区间 $(i,j)$ 之间的所有数使得 $i \oplus j$ 计入答案。

于是暴力转移可以得到一个 $O(n^2)$ 的代码。

::::error[$O(n^2)$ 暴力 DP]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int ll
#define ll long long
#define pb emplace_back
#define pr pair<int,int>
#define mp make_pair
#define endl "\n"
inline int read(){int x=0,f=1;char ch=getchar();while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}return x*f;}
void write(int x){if(x<0)putchar('-'),x=-x;if(x<10)putchar(x+'0');else write(x/10),putchar(x%10+'0');}
int ksm(int a,int b,int c){int ans=1;a%=c;ans%=c;while(b){if(b&1){ans*=a;ans%=c;}ans%=c;a*=a;a%=c;b>>=1;}return ans;}

int t,n,c; 
int f[100005],g[100005],x[100005];
signed main(){
    t=read();
    while(t--){
    	n=read();c=read();
    	for(int i=1;i<=n;i++) x[i]=read();
    	for(int i=0;i<=n+1;i++) f[i]=1e18;
    	f[0]=x[0]=0;
		x[n+1]=0;
		for(int i=1;i<=n+1;i++){
			for(int j=0;j<i;j++) f[i]=min(f[i],f[j]+(x[i]^x[j])+(i-j-1)*c);
		}
		cout<<f[n+1]<<endl;
	}
	return 0;
}



```

::::

考虑优化，先把 DP 转移式子拆一下：

$$f_i = \min_{j=0}^{i-1} (f_j +(x_i \oplus x_j) +(i-j-1)C )$$

$$=iC-C+\min_{j=0}^{i-1} (f_j - jC +(x_i \oplus x_j))$$

令 $g_i =f_i - iC$，转移方程即：

$$iC-C+\min_{j=0}^{i-1} (g_j +(x_i \oplus x_j))$$

于是问题转化为维护一些二元组 $(x,g)$，支持插入和对于给定的 $k$ 查询全局 $\min(g+x \oplus k)$。这个东西 01trie 好像不是很好维护啊（我写了一遍结果复杂度假完了），考虑换一种维护方式。

既然是和进制有关，那考虑值域分块的思想，将一个数的二进制分成上九位和下九位，这样插入是比较简单的，考虑如何维护查询。

对于一个 $a_i$，我们定义 $h_i = \frac{a_i}{512},l_i=a_i \text{bitand} 511$，其中 $\text{bitand} $ 即按位与。

于是 $a_i \oplus a_j = (512 \times (h_i \oplus h_j) ) + (l_i \oplus l_j)$。

所以 $O(n \sqrt{V})$ 预处理所有 $h_i$ 情况下了 $l_i$ 最小值，查询时 $O(\sqrt{V})$ 枚举所有高位即可得到最小值。

于是我们将复杂度优化到了 $O(n \sqrt{V})$。

::::success[代码]
```cpp
#include <bits/stdc++.h>
using namespace std;
#define int ll
#define ll long long
#define pb emplace_back
#define pr pair<int,int>
#define mp make_pair
#define endl "\n"
inline int read(){int x=0,f=1;char ch=getchar();while (ch<'0'||ch>'9'){if (ch=='-') f=-1;ch=getchar();}while (ch>='0'&&ch<='9'){x=x*10+ch-48;ch=getchar();}return x*f;}
void write(int x){if(x<0)putchar('-'),x=-x;if(x<10)putchar(x+'0');else write(x/10),putchar(x%10+'0');}
int ksm(int a,int b,int c){int ans=1;a%=c;ans%=c;while(b){if(b&1){ans*=a;ans%=c;}ans%=c;a*=a;a%=c;b>>=1;}return ans;}

int t,n,c; 
int f[100005],g[100005],x[100005];
int v[512][512];
int da[512][512];

signed main(){
    t=read();
    while(t--){
    	n=read();c=read();
    	for(int i=0;i<512;i++) for(int j=0;j<512;j++){v[i][j]=1e18;da[i][j]=1e18;}
    	for(int i=1;i<=n;i++) x[i]=read();
    	for(int i=0;i<=n+1;i++) f[i]=1e18;
    	g[0]=f[0]=x[0]=0;
    	x[n+1]=0;
    	int u=x[0]>>9,lw=x[0]&511;
    	v[u][lw]=min(v[u][lw],g[0]);
    	for(int h=0;h<512;h++){
    		for(int l=0;l<512;l++){
    			if(v[h][l]==1e18) continue;
    			for(int k=0;k<512;k++){
    				da[h][k]=min(da[h][k],v[h][l]+(l^k));
    			}
    		}
    	}
    	for(int i=1;i<=n+1;i++){
    		int ans=1e18;
    		int u=x[i]>>9,lw=x[i]&511;
    		for(int h=0;h<512;h++){
    			if(da[h][lw]==1e18) continue;
    			ans=min(ans,da[h][lw]+((h^u)<<9));
    		}
    		f[i]=i*c-c+ans;
    		g[i]=f[i]-i*c;
    		u=x[i]>>9,lw=x[i]&511;
    		v[u][lw]=min(v[u][lw],g[i]);
    		for(int k=0;k<512;k++){
    			da[u][k]=min(da[u][k],g[i]+(lw^k));
    		}
    	}
    	cout<<f[n+1]<<endl;
    }
    return 0;
}
```

::::

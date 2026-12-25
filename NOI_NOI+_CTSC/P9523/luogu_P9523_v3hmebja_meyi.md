写了个 $O(n^3)$ 但是常数很小且代码极短的做法，没想到赛时跑的飞快，在洛谷上测最慢的点也只有 1.44s。。。

此做法不是乱搞，思路极为朴素，几乎与暴力无异。定义 $f_{i,j}$ 表示计算出 $[i,j]$ 的最小代价，转移类似于典型的区间 dp。

具体来说，如果区间长度 $len>1$，那么有 $f_{i,j} \leftarrow \min(f_{i+1,j},f_{i,j-1})+A$，这是显然的。

考虑如何使用 $B$ 和 $C$，由于我们对字符串的处理均在末尾，所以左端点不变，只改变有端点，即从 $f_{i,j}$ 转移到 $f_{i,k+len-1}(k\geq i)$，很明显 $B$ 只会在代价中出现一次，即将 [i,j] 拷贝至剪贴板，剩下的部分则由 $A$ 和 $C$ 组成。

剩下的部分则很显然，不妨设总代价为 $sum$，那么 $sum$ 的初始值为 $B$，然后枚举 $k$，若 $s_{i..j}=s_{k..k+len-1}$，那么 $k\leftarrow k+len-1,sum\leftarrow sum+C$，然后 $f_{i,k}\leftarrow f_{i,j}+sum$，否则 $sum\leftarrow sum+A$。

若判断字符串相等使用的是哈希算法，则笔者主观上认为时间复杂度为 $O(n^3)$。

笔者并不知道该做法除了哈希之外的部分是否可以被 hack 或是被证明复杂度并非 $O(n^3)$，欢迎读者尝试并反馈。

代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define ri int
typedef unsigned long long ll;
const int base=2333,maxn=2510;
template<class T>inline bool ckmin(T &x,const T &y){return x>y?x=y,1:0;}
template<class T>inline bool ckmax(T &x,const T &y){return x<y?x=y,1:0;}
template<class T>inline void clear(T *arr,int siz,int val=0){memset(arr,val,sizeof(T)*(siz+1));}
ll A,bs[maxn],B,C,f[maxn][maxn],hsh[maxn];
inline ll get_hsh(int l,int r){return hsh[r]-hsh[l-1]*bs[r-l+1];}
int n;
char s[maxn];
int main(){
	scanf("%d%s%llu%llu%llu",&n,s+1,&A,&B,&C);
	bs[0]=1;
	memset(f,0x3f,sizeof f);
	for(ri i=1;i<=n;++i)bs[i]=bs[i-1]*base,f[i][i]=A,hsh[i]=hsh[i-1]*base+s[i];
	for(ri len=1;len<=n;++len)
		for(ri i=1;i+len-1<=n;++i){
			ri j=i+len-1;
			if(len>1)ckmin(f[i][j],min(f[i+1][j],f[i][j-1])+A);
			ll h=get_hsh(i,j),sum=B;
			for(ri k=i;k+len-1<=n;++k){
				if(get_hsh(k,k+len-1)==h){
					k+=len-1;
					sum+=C;
					ckmin(f[i][k],f[i][j]+sum);
				}
				else sum+=A;
			}
		}
	printf("%llu",f[1][n]);
	return 0;
}
```

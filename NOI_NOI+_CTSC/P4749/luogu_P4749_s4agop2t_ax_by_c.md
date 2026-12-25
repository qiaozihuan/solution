下文计算都在模 $7$ 意义下。

首先 $7$ 是个质数，所以循环节长度只可能是 $1$ 或 $7$，也就是说一个炉子要么只有一种最优方案，要么全部都是最优方案。

将全部都是最优方案的炉子删掉，问题相当于给定数组 $a$，每次操作可以给一个区间加上一个数，求使 $a$ 中元素全部变为零所需的最小操作次数。

考虑差分，令 $a'_i=a_i-a_{i-1}$，那么原操作相当于 $a'_l\leftarrow a'_l+x,a'_{r+1}\leftarrow a'_{r+1}-x$。

问题相当于从 $a'$ 找出尽可能多的互不相交的组，且每组数的和为零。因为如果有 $m$ 个数的和为零就可以用 $m-1$ 次操作使它们都变为零，所以答案就是 $n$ 减去组数。

显然可以先提出 $\{0\},\{1,6\},\{2,5\},\{3,4\}$，提完后至多只会剩下三种不同的数。

考虑 dp，设 $f_{i,j,k}$ 表示三种数各有 $i,j,k$ 个时可能的最大组数。

考虑将这些数排列，所有组排在最前面，那么组数就等于前缀和为零的位置个数。于是只需在平凡转移时和为零处加一即可。

时间复杂度 $O(n^3)$。

```cpp
#include<bits/stdc++.h>
using namespace std;
namespace ax_by_c{
const int N=505;
const int V=7;
int n,m,a[N],cnt[V],a_[3],xx,f[N][N][N];
void chk(int &x,int y){
	x=(x>y)?(x):(y);
}
void main(){
	cin>>n;
	for(int i=1;i<=n;i++){
		string s;
		cin>>s;
		bool fd=0;
		for(auto it:s)if(it!=s[0])fd=1;
		if(!fd)continue;
		a[++m]=0;
		string mx=s;
		for(int j=1;j<=6;j++){
			string tmp="";
			for(int k=1;k<=6;k++)tmp+=s[k];
			tmp+=s[0];
			s=tmp;
			if(s>mx){
				mx=s;
				a[m]=j;
			}
		}
	}
	n=m;
	for(int i=n;i>=1;i--)a[i]-=a[i-1],cnt[(a[i]%7+7)%7]++;
	int ans=cnt[0];
	cnt[0]=0;
	for(int i=1,j=6,k;i<=j;i++,j--){
		k=min(cnt[i],cnt[j]);
		cnt[i]-=k,cnt[j]-=k,ans+=k;
	}
	for(int i=0;i<7;i++)if(cnt[i])a_[xx++]=i;
	for(int i=0;i<=cnt[a_[0]];i++)
	for(int j=0;j<=cnt[a_[1]];j++)
	for(int k=0;k<=cnt[a_[2]];k++){
		int s=a_[0]*i+a_[1]*j+a_[2]*k;
		chk(f[i+1][j][k],f[i][j][k]+bool((s+a_[0])%7==0));
		chk(f[i][j+1][k],f[i][j][k]+bool((s+a_[1])%7==0));
		chk(f[i][j][k+1],f[i][j][k]+bool((s+a_[2])%7==0));
	}
	ans+=f[cnt[a_[0]]][cnt[a_[1]]][cnt[a_[2]]];
	printf("%d\n",n-ans);
}
}
int main(){
	ax_by_c::main();
	return 0;
}
```

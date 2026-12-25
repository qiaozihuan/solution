## 思路

注意到数据范围很小。考虑状压，设 $f_{i,S}$ 表示点 $i$ 前车站都被经过过的方案数，且 $[i,i+p-1]$ 这段区间内车站被第 $1$ 到 $k$ 辆车经过的状态为 $S$。那么只要一个状态 $S_1$ 能变成 $S_2$，就可以从 $f_{i-1,S1}$ 转移到 $f_{i,S2}$。观察我们的定义，可以发现，$S$ 若合法，则最高位必然为 $1$ 且其中 $1$ 的数量为 $k$。因为我们已经默认点 $i$ 被经过，而总共只有 $k$ 辆车。

考虑 $S_1$ 什么时候能转移到 $S_2$。每次移动相当于将 $S_1$ 中最前面的那辆车移除，并让它停靠在 $S_2$ 中没有被经过过的任意车站。因此，先将 $S_1$ 左移一位，若 $S_2$ 中恰有 $k-1$ 个被经过过的车站与当前 $S_1$ 中被经过过的车站吻合，则 $S_1$ 可以转移到 $S_2$。

但 $n$ 很大，怎么办？可以发现，如果把每个合法状态看做一个点，$S_1$ 可以转移到 $S_2$，就相当于在两点间连一条边，最终会建成一张图，产生一个邻接矩阵。问题可以转化为在图上走恰好 $n-k$ 步，能从初始点出发，并走回初始点的方案数。矩阵快速幂解决即可。

## 代码

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=200;
const int S=2e3+5;
const int mod=30031;
struct mat{
	int a[N][N];
	void build(){
		for(int i=1;i<=150;i++)a[i][i]=1;
	}
	void clear(){
		memset(a,0,sizeof(a));
	}
}a,ans;
int n,k,p,cnt,f[N];
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||ch>'9'){if(ch=='-')f=-1;ch=getchar();}
	while(ch>='0'&&ch<='9'){x=(x<<3)+(x<<1)+ch-'0';ch=getchar();}
	return x*f;
}
mat operator *(const mat x,const mat y){
	mat z;z.clear();
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=cnt;j++){
			for(int k=1;k<=cnt;k++){
				z.a[i][j]+=(x.a[i][k]*y.a[k][j])%mod;
				z.a[i][j]%=mod;
			}
		} 
	}
	return z;
}
bool check(int x,int y){
	x<<=1;
	int cnt=0;
	for(int i=0;i<p;i++){
		if((x&(1<<i))&&(y&(1<<i)))cnt++;
	}
	if(cnt==k-1)return 1;
	return 0;
}
void print(){
	/*for(int i=1;i<=cnt;i++){
		for(int j=1;j<=cnt;j++)cout<<a.a[i][j]<<" ";
		cout<<endl;
	}
	cout<<endl;
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=cnt;j++)cout<<ans.a[i][j]<<" ";
		cout<<endl;
	}
	cout<<endl;*/
}
signed main(){
	n=read();k=read();p=read();
	for(int i=(1<<(p-1));i<(1<<p);i++){
		if(__builtin_popcount(i)==k){
			f[++cnt]=i;
		}
	}
	for(int i=1;i<=cnt;i++){
		for(int j=1;j<=cnt;j++){
			if(check(f[i],f[j])){
				a.a[i][j]=1;//cout<<f[i]<<" "<<f[j]<<endl;
				//cout<<i<<" "<<j<<endl;
			}
		}
	}
	int t=n-k;ans.build();
	//print();
	//a=a*a;
	//print(); 
	while(t){
		if(t&1)ans=ans*a;
		print();
		a=a*a;
		print();
		t>>=1;
	}
	printf("%lld\n",ans.a[cnt][cnt]);
	return 0;
}

```

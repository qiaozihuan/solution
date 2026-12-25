```
        A B
. 0 1 2 3|4 . .
. . 0 1 2|3 . .
. . . 0 1|2 . .
. . . . 0|1 . .
```

如上，当扫描的位置从 A 右移一位到 B 的时候，扫描的范围实际上是从 A 的范围去掉 $0$ 的位置，再加上竖线右侧的位置得到的。

## 状态设计

所以考虑 $dp_{i,\{a_1,...,a_{k-1}\}}$ 表示满足了位置 $i$ 的条件，$j$ 的位置共有 $a_j$ 个矿产的方案数。

这里 $a_0$ 可以由 $b_i$ 减去 $a_1\sim a_{k-1}$ 得到且不参与转移，所以可以不用写到状态里。

## 转移

直接转移是简单的，对于每个状态枚举第 $i+1$ 列的位置是否有矿产，只转移总数符合条件的即可。

状态数 $O(nk!)$，转移 $2^{k}k$，故复杂度为 $O(nk!2^kk)$，足以通过。

似乎精细实现可以把转移的 $k$ 去掉。

## 优化

实际上这样转移有点浪费。

可以借鉴高维前缀和的思想，枚举转移的位，把所有状态一起转移。

但是这题不是做前缀和所以转移的枚举顺序要倒着来。

具体的，从 $i$ 转移到 $i+1$ 时：
- 令 $f_{i,\{a_0,...,a_{k-1}\}}=dp_{i,\{a_0,...,a_{k-2}\}}$。
- 枚举第 $0\leq j<k$ 位是否放置。
  - 如果不放，则保持原样，即 $f_{i,\{a_0,...,a_{k-1}\}}\leftarrow f_{i,\{a_0,...,a_{k-1}\}}$。
  - 如果要放，则有 $f_{i,\{a_0,...,a_{j}+1,...,a_{k-1}\}}\leftarrow f_{i,\{a_0,..,a_{k-1}\}}$。
  - 这个转移从大往小枚举状态并转移即可。
- 最后把和为 $b_{i+1}$ 的状态去掉 $a_0$ 保留下来即可。

注意这样转移后要同时存储 $a_{0\sim {k-1}}$，状态数会变成 $O(k!k)$。

于是对于每个 $i$ 的转移是 $O(k!k^2)$ 的，复杂度优化到 $O(nk!k^2)$。

但也没快多少就是了。

精细可以把空间复杂度压到 $O(k!)$，但是代码里的 $O(8^k)$ 也开的下还更方便。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
#define int long long
#define bit(i) (1<<((i)*3))
using namespace std;
const int mod=1000000007;int read();
int n,k,res,a[205],f[1<<21],hi[10];
void update(int t,int nw,int ad){
	if(t>=k){f[nw+ad]+=f[nw];return;}
	for(int j=hi[t];j>=0;j--) update(t+1,nw|(j<<(t*3)),ad);
}
void search(int t,int nw,int tot){
	if(t<0){int gt=f[nw];f[nw]=0;if(!tot){f[nw>>3]=gt%mod;}return;}
	for(int j=0;j<=hi[t];j++) search(t-1,nw|(j<<(t*3)),tot-j);
}
void output(int t,int nw){
	if(t>=k){res+=f[nw];return;}
	for(int j=0;j<=hi[t];j++) output(t+1,nw|(j<<(t*3)));
}
signed main(){
	n=read();k=read();
	for(int i=1;i<=n;i++) a[i]=read();
	f[0]=1;
	for(int i=1;i<=n;i++){
		for(int j=0;j<k;j++) hi[j]=k-j-1;
		for(int j=0;j<k;j++){
			update(0,0,1<<(j*3));hi[j]++;}
		search(k-1,0,a[i]);
	}
	for(int j=0;j<k;j++) hi[j]=k-j-1;
	output(0,0);printf("%lld\n",res%mod);
	return 0;
}
int read(){
	int Ca=0;char Cr=' ';int Cf=1;
	while(Cr<'0' || Cr>'9'){Cr=getchar();if(Cr=='-'){Cf=-1;}}
	while(Cr>='0' && Cr<='9'){Ca=Ca*10+Cr-48;Cr=getchar();}
	return Ca*Cf;
}
```

::::

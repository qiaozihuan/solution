[题目传送门](https://www.luogu.com.cn/problem/P12736)
## 思路
[双倍经验](https://www.luogu.com.cn/problem/P3295)

~~（两道紫太爽了）~~

题意：
> 给出 $m$ 条限制，每条限制包含三个整数 $a_i,b_i,l_i$，限制要求 $[a_i,a_i+l_i-1]$ 与 $[b_i,b_i+l_i-1]$ 颜色相同（一一对应）。问 $n$ 个数量的灯泡满足以上限制共有几种不同的排列数。

题目不要求在线处理，故考虑离线倍增。预期时间复杂度为 $O(n \log n)$。

考虑怎么做。

倍增之本质体现在 ST 表中。通常来讲，定义 $f_{i,j}$ 表示区间 $[i,i+2^j-1]$ 的某一个属性，当然前提条件是支持合并。$f_{i,0}$ 表示区间 $[i,i]$ 的结果，即 $i$ 单个的属性。且由于支持合并，则 $f_{i,j}$ 可以由 $f_{i,j-1}$ 和 $f_{i+2^{j-1},j-1}$ 合并而来。

回归题目，要求的是相同长度区间相同。我们不妨考虑一下**并查集**！只不过是多维并查集。

我们把原先的 $f$ 数组改成 $fa$ 数组，即 ST 表和并查集合并了！

考虑将询问的两个左端点 $a_i$ 和 $b_i$ 合并一下，即塞进同一个集合里。但又有长度要求怎么办？这时候使用第二维 $j$，倍增的来说就是 $fa_{i,j}$ 表示长度为 $2^j$ 的以 $i$ 为开始的区间的属性。

再看题目中的长度 $l_i$，直接二进制分解不就行了吗？

剩下就好做了，正常的 $O(n \log n)$ 合并即可。

代码如下，总时间复杂度为 $O(n \log n + m \log n)$，因为 $n,m$ 同阶，复杂度近似 $O(n \log n)$。

然后去做一下开头**双倍经验**那道题，会有意外收获！
## 代码
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
const int N=5e5+5;
int n,m,fa[N][25],ans;
int find(int x,int k){
	if(fa[x][k]!=x) fa[x][k]=find(fa[x][k],k);
	return fa[x][k];
}
void unionn(int x,int y,int k){
	x=find(x,k),y=find(y,k);
	if(x!=y) fa[y][k]=x;
}
signed main(){
    scanf("%lld%lld",&n,&m);
    for(int i=1;i<=n;i++)
    	for(int j=0;j<=20;j++)
    		fa[i][j]=i;
    while(m--){
    	int l1,r1,l2,r2,len;
    	scanf("%lld%lld%lld",&l1,&l2,&len);
        r1=l1+len-1,r2=l2+len-1;
    	for(int k=20;k>=0;k--)
    		if(l1+(1<<k)-1<=r1) unionn(l1,l2,k),l1+=(1<<k),l2+=(1<<k);
	}
	for(int j=20;j>=1;j--)
		for(int i=1;i+(1<<j)-1<=n;i++){
			int pos=find(i,j);
			unionn(i,pos,j-1);
			unionn(i+(1<<(j-1)),pos+(1<<(j-1)),j-1);
	    }
	for(int i=1;i<=n;i++)
	    if(fa[i][0]==i) ans++;
	printf("%lld",ans);
	return 0;
}
```
撒花！

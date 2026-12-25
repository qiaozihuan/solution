## 题意简述

定义函数族 $\mathcal F=\{f_i|f_i:\mathbb  F_p\to\mathbb Z_7,[x]_p\mapsto [[x]_p^{i+1}+[\mu]_p^{i+1}]_7\}$，求所有极大子集 $\mathcal S\subseteq\mathcal F$，使得 $\#\{[x]_p|\#\{f_i([x]_p)\}=1\}\ge\lceil\dfrac{p}{2}\rceil$。

## 题目分析

称两个函数是**关联的**，如果它们在至少一半的位置上取相同的值。考虑在关联的函数间连边，则子集是朋友圈的一个必要条件是对应点集成团。我们感性猜测，原图的边不多。实际上这个猜测是正确的，经检验，对于所有数据，原图的边最多甚至只有 $116$ 条，在至少一半的位置上取相同的值的团最多只有 $292$ 个。好像还有个概率论的证法，但是不太有说服力。

分四步做：求值、建图、找团、检验。

- 求值：直接快速幂即可做到 $\mathcal O(p^2\log p)$。
- 建图：考虑 bitset 优化建图，使用 bitset 存储每个函数值取 $0\sim6$ 时对应的位，即可做到 $\mathcal O(\dfrac{p^3}{w})$。
- 找团：从大到小依次加入结点，对于每个结点从前面的团中找到可以加入的拷贝并加入，依然使用 bitset 优化，时间复杂度 $O(\dfrac{kp^2}{w})$，其中 $k\le292$。
- 检验：对于每个找到的团检查其有没有被别的团包含，没有则输出，根据上述过程得到的团天然有序，无需再额外排序。

## 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
int t,p,u,c,n,i,j,k;
bitset<99>e[99],f[300],b[99][7],g[300][7];
int ksm(int a,int b){
	int r=1;
	while(b){
		if(b&1)r=r*a%p;
		a=a*a%p;
		b>>=1;
	}
	return r;
}
int main(){
	cin.tie(0)->sync_with_stdio(0);
	cin>>t;
	while(t--){
		cin>>p>>u;
		for(i=0;i<p;i++){
			e[i]=0;
			for(j=0;j<7;j++)b[i][j]=0;
			for(j=0;j<p;j++)b[i][(ksm(j,i+1)+ksm(u,i+1))%7][j]=1;
		}
		for(i=0;i<p;i++){
			for(j=i+1;j<p;j++){
				for(c=k=0;k<7;k++)c+=(b[i][k]&b[j][k]).count();
				if(2*c>=p)e[i][j]=e[j][i]=1;
			}
		}
		for(n=i=0;i<7;i++)g[0][i].set();
		for(i=p-1;~i;i--){
			u=n;
			for(j=0;j<=u;j++){
				if((e[i]&f[j])==f[j]){
					f[++n]=f[j];
					f[n][i]=1;
					for(c=k=0;k<7;k++){
						g[n][k]=g[j][k]&b[i][k];
						c+=g[n][k].count();
					}
					if(2*c<p)n--;
				}
			}
		}
		for(i=n;i;i--){
			for(j=i+1;j<=n;j++)if((f[i]&f[j])==f[i])break;
			if(j>n){
				for(j=0;j<p;j++)if(f[i][j])cout<<j<<' ';
				cout<<'\n';
			}
		}
		cout<<"END\n";
	}
}
```

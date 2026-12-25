# P14533 [RMI 2018] 松鼠 / Squirrel 题解
:::info[前言]
[**题目传送门。**](https://www.luogu.com.cn/problem/P14533)

模拟赛 T2，怎么感觉比 T1 的神秘树剖简单，哦原来 T1 可以用树状数组维护欧拉序，~~不过我不会~~。
:::
## 思路
首先考虑一个点如何被观测到。

显然地，因为只有整数点能挡住视线，所以我们有 $(x_1,y_1)$ 与 $(x_2,y_2)$ 能互相观测**当且仅当** $\gcd(|x_2-x_1|,|y_2-y_1|)=1$。  
所以只需要判断 $x-1$ 与 $y-1$ 是否互质即可判断能否被 $(1,1)$ 观测。

此时我们可以写一个朴素的暴力判断最大公约数是否为 $1$ 的算法，[但是连一半分都拿不到](https://www.luogu.com.cn/record/247985205)。

## 考虑优化
总跳跃次数最多为 $3\times10^8$，所以复杂度瓶颈在互质判断。

发现数据范围为 $2\le M,N\le50000$，而小于等于 $\sqrt{50000}$ 的质数只有 $48$ 个，最大为 $223$，可以考虑使用分解质因数法判断互质。

我们对每个数建立一个 $48$ 位的编码，若第 $i$ 个小于等于 $223$ 的质数是它的因数，则编码第 $i$ 位为 $1$，否则为 $0$。

这时候我们会发现一个数也可以有大于 $223$ 的质因数，
但是注意到对于一个 $1\le x\le50000$ 的数，最多只有 $1$ 个大于 $223$ 的质因数，所以可以单独存储。

这样判断互质只需要比对两个数：编码是否有均为 $1$ 的位置，或是否有相同的大于 $233$ 的质因数。  
前者用 bitset 优化可以达到接近 $O(1)$，后者为 $O(1)$。
## 代码
:::success[code]
```cpp line-numbers
#include<bits/stdc++.h>
#define int long long
using namespace std;
const int N=50009;
int m,n,F,ans,l[N];
const int p[48]={2,3,5,7,11,13,17,19,23,29,31	//所有小于等于sqrt(50000)的质数
,37,41,43,47,53,59,61,67,71,73,79,83,89,97,101
,103,107,109,113,127,131,137,139,149,151,157,
163,167,173,179,181,191,193,197,199,211,223};
bitset<48>mask[50009]; 
inline bitset<48>getb(int x){					//计算编码
	bitset<48>b;
	int k=x;
	for(int i=0;i<48;i++)
		if(x%p[i]==0){
			b.set(i);							//含有当前质因子
			while(k%p[i]==0)k/=p[i];			//计算剩余
		}
	if(x>1)l[x]=k;								//记录大于223的质因子
	return b;
}
inline bool ok(int x,int y){					//判断此点可否被观测
	if((mask[x]&mask[y]).any())return false;	//有相同小于等于223的质因子
	if(l[x]>1&&l[y]>1&&l[x]==l[y])return false; //有相同大于223的质因子
	return true;								//互质
}
inline void cal(int x,int y){
	if(x==1&&y==2||x==2&&y==1)ans++;			//特判
	if(x<=1||y<=1||x>n||y>m)return;				//防越界
	if(ok(x-1,y-1))ans++;						//贡献
}
void solve(int x,int y,int op,int k){
	if(k<1||x<1||y<1||x>n||y>m)return;
	if(op==1){									//北
		for(int i=1;i<=k;i++)cal(x-i,y);
		if(k>1){
			solve(x-k,y,8,k>>1);
			solve(x-k,y,2,k>>1);
		}
	}
	else if(op==3){								//东
		for(int i=1;i<=k;i++)cal(x,y+i);
		if(k>1){
			solve(x,y+k,2,k>>1);
			solve(x,y+k,4,k>>1);
		}
	}
	else if(op==5){								//南
		for(int i=1;i<=k;i++)cal(x+i,y);
		if(k>1){
			solve(x+k,y,4,k>>1);
			solve(x+k,y,6,k>>1);
		}
	}
	else if(op==7){								//西
		for(int i=1;i<=k;i++)cal(x,y-i);
		if(k>1){
			solve(x,y-k,6,k>>1);
			solve(x,y-k,8,k>>1);
		}
	}
	else if(op==2){								//东北
		for(int i=1;i<=k;i++)cal(x-i,y+i);
		solve(x-k,y+k,1,k);
		solve(x-k,y+k,3,k);
	}
	else if(op==4){								//东南
		for(int i=1;i<=k;i++)cal(x+i,y+i);
		solve(x+k,y+k,3,k);
		solve(x+k,y+k,5,k);
	}
	else if(op==6){								//西南
		for(int i=1;i<=k;i++)cal(x+i,y-i);
		solve(x+k,y-k,5,k);
		solve(x+k,y-k,7,k);
	}
	else{										//西北
		for(int i=1;i<=k;i++)cal(x-i,y-i);
		solve(x-k,y-k,7,k);
		solve(x-k,y-k,1,k);
	}
}
signed main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
	for(int i=1;i<50009;i++)mask[i]=getb(i);	//预处理编码
	cin>>n>>m>>F;
	for(int i=0,x,y,z;i<F;i++){
		cin>>x>>y>>z;
		cal(x,y);								//起点
		solve(x,y,1,z);							//从北方向开始
	}
	cout<<ans<<endl;
	return 0;
}
```
:::
时间复杂度约为 $O(k)$，其中 $k$ 为松鼠跳的次数。  
由于总跳跃次数最多为 $3\times10^8$，所以可以通过本题。

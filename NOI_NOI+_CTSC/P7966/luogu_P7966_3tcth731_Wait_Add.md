## 先分析超正方体由什么边组成：
这是一个二维正方体（0123）。  
![](https://cdn.luogu.com.cn/upload/image_hosting/08sukfac.png) 

将正方体上每个点加 $2^2=4$ 便得到了它的复制正方体（4567）。  
再将二维正方体（0123）与二维正方体（4567）对应边连线就得到了三维正方体。  
![](https://cdn.luogu.com.cn/upload/image_hosting/wnookbol.png) 
***
## 做法：
以样例三举例

```
3
0 1
0 2
0 3
```
假设已经用树 $abc$ 装满了二维正方体，现需要在树的 $a$ 点上加一条边 $a\longrightarrow d$。  
![](https://cdn.luogu.com.cn/upload/image_hosting/kk5hn0yg.png) 

复制正方体（0123）得到正方体（4567）**（设为步骤 1）**。  
![](https://cdn.luogu.com.cn/upload/image_hosting/f2yrszw8.png) 

如果此时直接将正方体（0123）与复制正方体（4567）对应点相连，新建的边重合，方案不合法。  
考虑将正方体（4567）相邻的/**异或等于 1** 的两点交换。**（设为步骤 2）**。  
如：4 和 5 交换，6 和 7 交换。  
![](https://cdn.luogu.com.cn/upload/image_hosting/7zrac97j.png) 

再从每棵树的 $a$ 点新建一条边，连向的点为此树的 $d$ 点，**（设为步骤 3）**。  
![](https://cdn.luogu.com.cn/upload/image_hosting/r5ilam2y.png) 

正好覆盖三维正方体上每一条边，方案合法。
***
## 正确性证明：
设性质 $F$：
> $x$ 为高维正方体中某点的编号。  
> 若 $x$ 能与某棵树的 $a$ 点对应，则 $x\operatorname{xor}1$ 不能与任何树的 $a$ 点对应。  
> 反之，则 $x\operatorname{xor}1$ 与某棵树的 $a$ 点对应。

在一维正方体中，显然满足性质 $F$，
考虑每个步骤对性质影响：
 * **（步骤 1）**，将正方体复制为两个正方体，任然满足性质 $F$。
 * **（步骤 2）**，将复制正方体中**异或等于** 1 的点交换，任然满足性质 $F$。
 * **（步骤 3）**，从每棵树的 $a$ 点新建一条边连向 $b$ 点，由于每棵树的 $a$ 满足性质 $F$ ，所以每棵树的 $b$ 也满足性质 $F$。

 所以图始终满足性质 $F$。  
 于是正方体中若 $x$ 能与某棵树的 $a$ 点对应，  
 则 $x\operatorname{xor}1$ 不能与任何树的 $a$ 点对应，  
 则**步骤 3** 中 $x$ 连向的 $y$ 是 $x\operatorname{xor}1$ 的复制，也不能与任何树的 $a$ 点对应。   
 能实现新建的边不重合，方案合法。
 ***
 ## code
 ```c++
#include<bits/stdc++.h>
using namespace std;
const int N=2e5+100;
int n,k,bas=1;
//bas为当前正方体的节点个数
vector<int>sid[20];
//树的节点编号从0开始
//正方体的节点编号从0开始
//树的编号从1开始
int sec[N][20];//sec[i][j]表示正方体中的i是第几棵树的j节点
int ans[N][20];//ans[k][j]表示第k棵树的j节点对应正方体的编号

void sol(int x,int y){
	
	for(int i=0;i< bas;i++){
		if(bas==1)	break;
		for(int j=0;j<=n;j++)
			if(sec[i][j])
				sec[bas+(i^1)][j]=sec[i][j]+bas/2;
	}
	
	for(int i=0;i< bas;i++)
		if(sec[i][x])	sec[i+bas][y]=sec[i][x];
		else			sec[i][y]=sec[i+bas][x];
	
	bas*=2;
}

void dfs(int u,int fa){
	for(int v:sid[u])
		if(v!=fa)	sol(u,v),dfs(v,u);
}

int main(){
	cin>>n;
	int x,y;
	for(int i=1;i<=n;i++){
		cin>>x>>y;
		sid[x].push_back(y);
		sid[y].push_back(x);
	}
	
	sec[0][0]=1;
	dfs(0,-1);
	
	for(int i=0;i<=n;i++)
		for(int j=0;j<=(1<<n)-1;j++)
			ans[sec[j][i]][i]=j;
	
	int k=(1<<(n-1));
	cout<<k<<'\n';
	for(int i=1;i<=k;i++){
		for(int j=0;j<=n;j++)
			cout<<ans[i][j]<<" ";
		cout<<'\n';
	}
	return 0;
}
 ```

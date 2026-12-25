## 题意描述
A,B,C 三个人，A 欠 B $x_1$ 元，B 欠 C $x_2$ 元，C 欠 A $x_3$ 元。他们都有 $100,50,20,10,5,1$ 元钞票若干张。要还清债务，求交换钞票次数的最小值。若无解，输出 `impossible`。

$|x_i|\le1000$，每人 $10,5,1$ 元总张数不超过 $30$，钞票总额不超过 $1000$ 元。

## 题解
首先我们可以通过 $x_i$ 计算出三个人的净收入/净支出（收入为正，支出为负，下同），分别用 $q_a,q_b,q_c$ 表示。其中 $q_c=-q_a-q_b$，因此不用记录 $q_c$。

一个人可以同时给两个人同一种钞票，这就需要此人给其余两个人的钞票张数不能超过自己已有张数，这看起来十分棘手。但是注意到不同种钞票之间互不干扰，因此我们可以先枚举目前要交换哪种钞票，再考虑交换张数。

具体地，设对于第 $step$ 种钞票，A 和 B 的净收入/净支出分别为 $i,j$ 张。则 C 的净收入/净支出为 $-i-j$ 张。设编号为 $k$ 的人钞票数量为 $b_{k,step}$。则钞票够用，当且仅当 $-i\le b_{0,step}$ 且 $-j\le b_{1,step}$ 且 $i+j\le b_{2,step}$。此时交换总张数为 $\max\{|i|,|j|,|i+j|\}$。

状态设计为 $f_{step,q_a,q_b}$，无脑记忆化搜索即可。

下面证明时间复杂度。记钞票种数 $D=6$，最大总金额 $W=1000$，最大总钞票数 $S\approx80$，则状态数为 $O(DW^2)$，转移复杂度为 $O(S^2)$，所以最坏时间复杂度为 $O(DW^2S^2)$。然而有许多状态是重复的或是不可达的，所以跑不满。

```cpp
#include<bits/stdc++.h>
using namespace std;
int x1,x2,x3,a[3],b[3][6],sum[6],c[6]={100,50,20,10,5,1},inf=0x3f3f3f3f;
unordered_map<int,unordered_map<int,int> > f[6];
int dfs(int step,int qa,int qb){
	if(step==6){
		if(qa==0&&qb==0) return 0;
		return inf;
	}
	if(f[step][qa].find(qb)!=f[step][qa].end()) return f[step][qa][qb];
	int res=inf;
	for(int i=-b[0][step];i<=sum[step];i++)
		for(int j=-b[1][step];j<=sum[step];j++){
			if(i+j>b[2][step]) continue;
			res=min(res,dfs(step+1,qa-i*c[step],qb-j*c[step])+max({abs(i),abs(j),abs(i+j)}));
		}
	return f[step][qa][qb]=res;
}
int main(){
	scanf("%d%d%d",&x1,&x2,&x3);
	a[0]-=x1,a[1]+=x1;
	a[1]-=x2,a[2]+=x2;
	a[2]-=x3,a[0]+=x3;
	for(int i=0;i<3;i++)
		for(int j=0;j<6;j++){
			scanf("%d",&b[i][j]);
			sum[j]+=b[i][j];
		}
	if(dfs(0,a[0],a[1])==inf) printf("impossible");
	else printf("%d",dfs(0,a[0],a[1]));
}
```

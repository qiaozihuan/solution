## 题意：

题目传送门。

[P2575](https://www.luogu.com.cn/problem/P2575)

## 思路：

#### 省流（题意转换）：

棋盘大小为 $n\times 20$，其中每一个棋子向右单向移动，故每行间互不影响，可以看成 $n$ 个子游戏。

对于每一个子游戏，棋子单向移动，是一个典型的阶梯博弈。

所以只需单独处理每一行的阶梯 Nim，最后用处理一个 SG 函数即可。

#### 阶梯 Nim：

在一个阶梯上，每一级上有一些石子，每次只能选择以个棋子向下移动一格，无法移动者输，问先手是否有必胜策略。

对于这个问题，若石子在偶数级上，先手移动后，后手可以模仿，对答案无影响；若石子在奇数级上，先手动后变为偶数级，对后手来说无影响。

所以，对于这类问题的答案 $ans_i$ 为所有奇数级上的石子的异或和。

若 $ans$ 为 $0$，则先手无必胜策略，反之，先手有。

#### SG 函数：

[例题P1247](https://www.luogu.com.cn/problem/P1247)

若要继续了解，[P3185](https://www.luogu.com.cn/problem/P3185) 也算例题。

由于 $n$ 行之间是互不影响的，且每一行都是整个博弈的子任务。

所以最终答案 $ans$ 为每行的 $ans_i$ 的异或和。

## CODE：

以下为完整的代码。

~~~cpp
#include<bits/stdc++.h>
using namespace std;
int read(){
	int x=0,f=1;
	char ch=getchar();
	while(ch<'0'||'9'<ch){
		if(ch=='-') f=-1;
		ch=getchar();
	}
	while('0'<=ch&&ch<='9'){
		x=(x<<1)+(x<<3)+(ch&15);
		ch=getchar();
	}
	return f*x;
}
bool b[25];
void solve(){
	int ans=0,n=read();				//多测记得初始化，清空ans
	for(int i=1; i<=n; i++){
		int m=read(),tag=0,tot=0;		//tag记录是奇数级还是偶数级，而tot记录同级上的棋子个数
		for(int j=1; j<=m; j++) b[read()]=1;
		for(int j=20; j>=0; j--)
			if(!b[j]){
				if(tag) ans^=tot;
				tot=0,tag^=1;		//打标记
			}else tot++,b[j]=0;		//记录同级的棋子个数加初始化
	}
	if(ans) printf("YES\n");
	else printf("NO\n");
}
signed main(){
	int T=read();
	while(T--) solve();
}
~~~

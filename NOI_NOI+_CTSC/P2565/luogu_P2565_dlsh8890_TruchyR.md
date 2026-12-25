$n$ 个点 $n$ 条出边显然是一个内向基环森林。

环外面的点是简单的，直接按照拓扑序给这些骰子填连续的数即可做到 $100\%$ 胜率。

环内，环长 $\leq 2$ 显然无法做到胜率都大于一半。猜想环长 $\geq 3$ 一定有解。

先只考虑环长为 $3$ 的情况。

观察样例三可以得到 $m=4$ 的构造。

||$1$|$2$|$3$|$4$|$5$|$6$|$7$|$8$|$9$|$10$|$11$|$12$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|$1$|√||||||√|√|√||||
|$2$||||√|√|√||||||√|
|$3$||√|√|||||||√|√||

第 $i$ 行第 $j$ 列打勾代表给第 $i$ 个骰子分配数字 $j$。

算一下就可以知道这个构造满足条件。

这种连续三个的段启发我们进行进一步的构造。

||$1$|$2$|$3$|$4$|$5$|$6$|$7$|$8$|$9$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|$1$|√||||||√|√||
|$2$||||√|√|√||||
|$3$||√|√||||||√|

具体的，设 $l=\left\lfloor\dfrac{m-1}{2}\right\rfloor$，$r=\left\lfloor\dfrac{m}{2}\right\rfloor+1$，从小到大分配 $1\sim 3m$：
- 分配 $l$ 个数给 $1$ 号。
- 分配 $r$ 个数给 $3$ 号。
- 分配 $m$ 个数给 $2$ 号。
- 分配 $r$ 个数给 $1$ 号。
- 分配 $l$ 个数给 $3$ 号。

除了 $3$ 号与 $1$ 号的之外的对，获胜概率为 $\dfrac{r}{m}$ 显然满足条件。

对于 $3$ 号与 $1$ 号，能赢的对数是 $l(r+m)\geq \dfrac{3}{4}m^2-m-1$。算一下可以知道对除了 $m=4$ 的情况外都是对的。

然后基本就做完了。

对于环长 $>3$ 的情况，两种构造的 $2$ 号骰子都可以直接堆叠，如下。

||$1$|$2$|$3$|$4$|$5$|$6$|$7$|$8$|$9$|$10$|$11$|$12$|$13$|$14$|$15$|$16$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|$1$|√|||||||||√|√|√|||||
|$2$|||||||√|√|√|||||||√|
|$3$||||√|√|√|||||||||√||
|$4$||√|√||||||||||√|√|||

||$1$|$2$|$3$|$4$|$5$|$6$|$7$|$8$|$9$|$10$|$11$|$12$|$13$|$14$|$15$|$16$|$17$|$18$|$19$|$20$|
|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|:-:|
|$1$|√|√||||||||||||||√|√|√|||
|$2$|||||||||||√|√|√|√|√||||||
|$3$||||||√|√|√|√|√|||||||||||
|$4$|||√|√|√||||||||||||||√|√|

代码也不难，里面附了 $n=4,m=6$ 的示例。

::::info[完整代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
const int MX=205;int read();
int n,m,cnt=0,fa[MX],d[MX];queue<int> q;
vector<int> v,g,res[MX];
signed main(){
	n=read();m=read();
	for(int i=1;i<=n;i++){fa[i]=read();d[fa[i]]++;}
	for(int i=1;i<=n;i++){if(fa[fa[i]]==i){
		printf("0\n");return 0;}}
	for(int i=1;i<=n;i++) if(!d[i]) q.push(i);
	while(q.size()){
		int t=q.front();
		q.pop();v.emplace_back(t);
		if(!(--d[fa[t]])) q.push(fa[t]); 
	}
	for(int t=1;t<=n;t++){
		if(!d[t]) continue;
		g.clear();int i=t;
		do{
			g.emplace_back(i);
			d[i]=0;i=fa[i];
		}while(i!=t);
		int ls=g.size();
		if(m==4){
			for(int j=ls-1;j>=0;j--){for(int k=0;k<3;k++){
				res[g[j*(j<ls-1 || k)]].emplace_back(++cnt);}}
			res[g[ls-1]].emplace_back(++cnt);
			for(int j=ls-1;j>=1;j--){
				res[g[j]].emplace_back(++cnt);}
		}else{
			int l=(m-1)/2,r=m/2+1;
			for(int j=0;j<l;j++) res[g[0]].emplace_back(++cnt);
			for(int j=0;j<r;j++) res[g[ls-1]].emplace_back(++cnt);
			for(int j=ls-2;j>=1;j--) for(int k=0;k<m;k++)
				res[g[j]].emplace_back(++cnt);
			for(int j=0;j<r;j++) res[g[0]].emplace_back(++cnt);
			for(int j=0;j<l;j++) res[g[ls-1]].emplace_back(++cnt);
		}
	}
	while(v.size()){
		int t=v[v.size()-1];
		v.pop_back();
		for(int j=0;j<m;j++)
			res[t].emplace_back(++cnt);
	}
	for(int i=1;i<=n;i++){
		for(auto j:res[i]) printf("%d ",j);
		printf("\n");
	}
	/*
	m=4
	 n=4 m=4
	  O                 O O O
	              O O O             O  
	        O O O                 O      
	    O O                   O O
	      
	m!=4
 	 n=3 m=3
	  O           O O
	        O O O
	    O O           O
	    
	 n=4 m=5
	  O O                           O O O
	                      O O O O O
	            O O O O O 
	      O O O                           O O
	    
	 n=4 m=6
	  O O                                 O O O O
	                          O O O O O O
	              O O O O O O                     
	      O O O O                                 O O

	 (m/2+1)(m/2-1)+m(m/2-1)
	=0.75m^2-m-1
	*/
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

这题的做法有很多，下面只介绍一种最简单的做法—— bitset。  
#### 算法介绍
由于题目中的条件是求一个交集，而 bitset 可以在  $O(\frac{n}{w})$ 的相对较低的复杂度内快速求出两个集合的交集，所以考虑用 bitset。  
于是乎，我们很容易地想到如下算法：

1. 将 $a$、$b$、$c$ 从小到大排序，并求出每一个数在原数组中的下标，将得到的三个下标数组定义为 $h_1$、$h_2$、$h_3$ 。  
1. 将这三个下标数组中每一个前缀所组成的、由下标构成的集合用 bitset 表示出来。
1. 同时，设一个集合数组 $b$，初始时，假设现在遍历到了 $h_0$ 中的第 $i$ 个元素，且 $h_1$ 到 $h_{i-1}$ 构成的集合为 $S$，则令：
$$  b_{h_{0_i}}=b_{h_{0_i}} \cap S
1. 更新完毕之后，维护 $S$ 集合。算法结束之后，枚举 $i$，用 $b_i$ 的大小更新答案即可。
    
这个算法有两个问题：
 * 无法处理重复的元素。
 * 空间复杂度过高。
   
上述的第一个问题比较好解决，用线性表（例如栈）来维护相同元素，遇到不同元素或到结尾的时候，一边清空栈、一边计算答案即可。  
对于第二个问题，我们可以将整个序列分成若干段，在计算交集时，只有这个段内的数字有资格被计算（即只有它们能入栈，而其它的操作仍照常进行（例如更新 $S$ 集合）。
#### 正确性证明
显然。  
由于 bitset 求一次交集的时间复杂度为 $O(\frac{n}{w})$，而总共要求 $n$ 次交集，所以总时间复杂度为 $O(\frac{n^2}{w})$。
#### 代码实现
code：
```cpp
#include<bits/stdc++.h>
using namespace std;
const int N=1e5+5;
int n,u,a[3][N],h[3][N],stk[N],tot;
int ans[N];
bitset<N>b[(N/3)+5],sum_set;
int main(){
	ios::sync_with_stdio(0);cin.tie(0);cout.tie(0);
	cin>>n>>u;
	for(int i=1;i<=n;i++){
		for(int j=0;j<=2;j++){
			cin>>a[j][i];
			h[j][i]=i;
		}
	}
	for(int i=0;i<3;i++){
		sort(h[i]+1,h[i]+n+1,[&](int x,int y)->bool{
			return a[i][x]<a[i][y];
		});
//		for(int j=1;j<=n;j++){
//			cerr<<h[i][j]<<' ';
//		}
//		cerr<<'\n';
	}
	int len=(n/3)+1;
	for(int k=0;k<=2;k++){//分成3批计算
		for(int i=1;i<=len;i++){
			b[i].set();
		}
		for(int i=0;i<=2;i++){
			sum_set.reset();
			for(int j=1;j<=n;j++){
				while(tot&&(a[i][h[i][j]]!=a[i][stk[tot]])){
//					cerr<<i<<' '<<tot<<' '<<h[i][j]<<' '<<stk[tot]<<'\n';
//					for(int w=1;w<=10;w++){
//						cerr<<b[stk[tot]-k*len][w];	
//					}
//					cerr<<'\n';
//					for(int w=1;w<=10;w++){
//							cerr<<sum_set[w];
//					}
					b[stk[tot--]-k*len]&=sum_set;
				}
	
				if(k*len<h[i][j]&&h[i][j]<=(k+1)*len){
					stk[++tot]=h[i][j];
				}
				sum_set[h[i][j]]=1;	
			}
			while(tot){
				b[stk[tot--]-k*len]&=sum_set;
			}
		}
		for(int i=1;i<=len&&(k*len+i<=n);i++){
//			cerr<<k*len+i<<'\n';
//			for(int j=1;j<=10;j++){
//				cerr<<b[i][j];
//			}
//			cerr<<'\n'<<b[i].count()-1<<'\n';
			ans[b[i].count()-1]++;
		}
	}
	for(int i=0;i<n;i++){
		cout<<ans[i]<<'\n';
	}
	return 0;
}
```

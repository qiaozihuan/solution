考虑 DP。

记 $pe_i$ 表示从点 $i$ 向左跳能跳到的最远的点。考虑统计以 $i$ 点结尾的点对，记以 $i, pe_i, pe_{pe_i}, \cdots$ 组成的集合为 $S$。

先证明若 $(u, i)$ 是单径岛屿对（即从第 $u$ 座岛屿到第 $i$ 座岛屿的长度最短的路径仅有一条，包括 $u = i$ 的情形），其路线为 $u \to a_1 \to a_2 \to \cdots \to a_k (a_k = i)$，则 $a_1, a_2, \cdots, a_k \in S$，且任意 $j \ne 1$，有 $a_{j-1} = pe_{a_j}$。

::::info[证明]
简单来讲（边界没讨论，但同理），设 $a_j \notin S$ 且 $a_{j+1} \in S$，令 $x$ 为 $S$ 中比 $a_j$ 小的第一个数，则 $u \to a_1 \to a_2 \to \cdots \to a_{j-1} \to x \to a_{j+1} \to \cdots \to a_k$ 自然也是一种路径。

而任意 $j \ne 1$，有 $a_{j-1} = pe_{a_j}$ 是因为不这样的话，要么二者间无法到达，要么不是最短路径。
::::

同样的，我们可以得到若 $(u, i)$ 是双径岛屿对，则这两条路径有且只有 $1$ 个不同点，并且不同的这个点一个属于 $S$（暂时设为 $x$），另一个为 $x + 1$，其余的点都属于 $S$，且有 $a_{j-1} = pe_{a_j}$（如果 $a_j$ 或 $a_{j-1}$ 是那对不同的点，则取为 $x$）。

## 考虑怎么 DP

容易想到的一种做法是记 $f_i$ 为以 $i$ 结尾的双径岛屿对有几个，最后加起来即可，但是发现这样不太好实现 ~~（反正我没想出来怎么写）~~。但是我们可以发现若 $u \in [pe_i, i]$，则 $(u, i)$ 一定为单径岛屿对，而双径岛屿对的 $u$ 一定在 $pe_i$ 左。那我们考虑如下 DP。

记 $f_{i, 1/2}$ 为以 $i$ 结尾的单/双径岛屿对有几个，那么 $f_{i, 1}$ 就是 $f_{pe_i, 1}$ 中去掉因加入 $pe_i + 1$ 至 $i$ 这些数变为双径的左端点，然后再加上左端点在 $[pe_i, i]$ 的单径岛屿对。即 $f_{i, 1} = i - pe_i + 1 + f_{pe_i, 1} - pe_i + pe_{pe_i + 1} - 1$，但是要注意，若 $pe_{pe_i + 1} = pe_{pe_i}$，就只有 $f_{i, 1} = i - pe_i + 1$。

而 $f_{i,2}$ 为 $f_{pe_i, 1}$ 中因加入 $pe_i + 1$ 至 $i$ 这些数变为双径的左端点，以及 $f_{pe_i, 2}$ 中去掉因加入 $pe_i + 1$ 至 $i$ 这些数变为多径的左端点。

~~那么就可以开写了~~，写着写着你就会发现一件事，$f_{pe_i, 2}$ 中因加入 $pe_i + 1$ 至 $i$ 这些数变为多径的左端点不好统计啊，即当 $pe_{pe_i + 1} = pe_{pe_i} + 1$ 时，$f_{pe_i, 2}$ 中不同的点为 $pe_{pe_i}$ 与其加 $1$ 的会变为多径，其他的还是双径。这该怎么办呢？

再加一种状态就行了，记 $f_{i, 0}$ 表示以 $i$ 结尾的双径岛屿对，且不同的点不是 $pe_i$ 与 $pe_i + 1$ 的有几个，而 $f_{i, 2}$ 改为表示不同的点是 $pe_i$ 与 $pe_i + 1$ 的双径岛屿对有几个，$f_{i, 1}$ 不变。这下转移起来就方便了。

对于初值，我们容易发现当 $i \le 3$ 时，$f_{i,1} = i$（即所有左端点都为单径）。

## 复现的 Code：

预处理 $pe$，DP 时每个 $i$ 只做常数次转移，总时间复杂度 $O(N)$。

DP 部分按 $|S|$ 分别为 $2, 3$ 或更多进行了一些分类讨论（为 $1$ 的情况并入 $2$），写起来可以减少转移细节。还有，要注意算 $f_{i, 2}$ 时可能会用到 $pe_{pe_i + 2}$，若 $pe_i + 2 > i$ 可能会出问题，大于时只能取 $i$。

::::success[已过洛谷数据]
```cpp line-numbers
#include<stdio.h>
#include<iostream>
const int N=2000010;
using namespace std;
int c,T,n,pe[N];
long long d,a[N],res,f[N][3];
int main(){
	//freopen("migrate.in","r",stdin);
	//freopen("migrate.out","w",stdout);
    cin>>c>>T;
    while(T--){
        scanf("%d%lld",&n,&d);
        for(int i=1;i<=n;i++)scanf("%lld",&a[i]);
        //计算 pe
		pe[n+1]=n+1;
        for(int i=n;i>0;i--){
            pe[i]=min(pe[i+1],i);
            while(pe[i]>1&&a[i]-a[pe[i]-1]<=d)--pe[i];
        }f[1][1]=1,f[2][1]=2,f[3][1]=3;res=0;
        for(int i=4;i<=n;i++){
            f[i][0]=f[i][1]=f[i][2]=0;
            if(pe[i]==pe[pe[i]]){//|S|=1或2
				f[i][1]=i-pe[i]+1;
				continue;//能到的 i 的都只能直接到
			}if(pe[pe[i]]==pe[pe[pe[i]]]){//|S|=3
                f[i][1]=i-pe[pe[i]]+1-pe[i]+pe[pe[i]+1];
                f[i][2]=pe[min(pe[i]+2,i)]-pe[pe[i]+1];
				continue;//自己模拟一下就行
            }f[i][1]=i-pe[i]+1;//|S|更多
            if(pe[pe[i]+1]>pe[pe[i]]){
                f[i][1]+=f[pe[i]][1]-pe[i]+pe[pe[i]+1]-1;
                f[i][0]=f[pe[i]][0]+f[pe[i]][2]*(pe[pe[i]+1]>pe[pe[i]]+1);//对应这去掉f[pe[i]][2]中会变多径的情况
                f[i][2]=pe[min(pe[i]+2,i)]-pe[pe[i]+1];
            }else if(pe[min(pe[i]+2,i)]>pe[pe[i]]){
                //f[pe[i]][2]的都会变为多径
                f[i][2]=f[pe[i]][1]-pe[i]+pe[min(pe[i]+2,i)]-1;
            }
        }for(int i=4;i<=n;i++)res+=f[i][2]+f[i][0];
        printf("%lld\n",res);
    }return 0;
}
```
::::

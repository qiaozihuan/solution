### 题目链接：[Mondriaan's Dream](https://www.luogu.com.cn/problem/P10975)
### 题目大意：
在 $h \times w（1 \le h,w \le 11）$ 的网格中放满 $1 \times 2$ 的木条，问有几种放置方案。
### 题目思路：
这道题一看就是一道**状压 DP**，不知道的戳这：**[状压 DP](https://blog.csdn.net/u013377068/article/details/81054112)**

#### 首先确定状态：

假设是从左上角开始依次从左至右从上至下的放方块，那么可以得出结论：假设现在要放的点为 $(i,j)$，大小按照字典序（先按行，后按列）。那么对于所有的点 $(i',j') \ge (i,j)$ 一定是还没有放；对于所有 $(i', j') < (i-1,j)$ 的点一定是已经放了方块的。

然后放置一个位置 $(i, j)$ 的时候有三种方式，分别是**不放**，**向上竖着放**，**向左横着放**；如果是**不放**，那么 $(i-1, j)$ 位置一定是已经铺了的，否则不可能转移到一个合法的状态；如果是**向上竖着放**，那么 $(i-1,j)$ 一定要是未铺的；如果**向左横着放**，那么 $(i,j-1)$ 一定是未铺的。

本题还可以转化为从多段图的一个节点到达另一个节点的路径个数，矩形里的每一个方块都是一个阶段。而且递推的时候要求一个阶段只需要用到他的上一个阶段，所以可以用**滚动数组**实现（优化空间）。


---


### 那么直接上代码：
```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long//十年OI一场空，不开 long long 见祖宗。
int n,m,res;
int f[13][1<<13];
inline void init(){//初始化
	memset(f,0,sizeof(f));
	res=0;
}
signed main(){
	ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    while(true){
    	cin>>n>>m;
    	if(n==0&&m==0)	break;
    	init();//每一次都要清空数组！
        f[res][(1<<m)-1]=1;
        for(int i=0;i<n;i++)
            for(int j=0;j<m;j++){
                res^=1;
				for(int l=0;l<1<<m;l++)	f[res][l]=0;
				for(int k=0;k<1<<m;k++){
                    int cnt=f[res^1][k];
                    if(k&(1<<m-1)){
                        f[res][(k<<1^1<<m)]+=cnt;
                        if(j&&!(k&1))	f[res][(k<<1^1<<m)+3]+=cnt;
                    }
                    else if(i!=0)	f[res][(k<<1)+1]+=cnt;
                }                
            }
		cout<<f[res][(1<<m)-1]<<'\n';
    }
    return 0;
}
```

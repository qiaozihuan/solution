怎么题解区大佬都用的是三进制，甚至还有用插头 DP 的。这里提供一个简单好想的轮廓线 DP 做法。

首先对于一个格子（图中的棕色格子），它的轮廓线长度为 $2m+1$，是下面的蓝色格子：

![](https://cdn.luogu.com.cn/upload/image_hosting/k2k6odgm.webp)

然后轮廓线的状态就可以简单地用最多 $21$ 位二进制表示出来，对应的位为 $1$ 表示被占用，格子上的数字就是对应的位是从低到高第几位。

对于一个格子，我们有三种选择：

1. 不放海报；
2. 以这个格子为右下角，竖着放一张海报；
3. 以这个格子为右下角，横着放一张海报。

然后对于竖着放和横着放的海报，分别要求下图中的粉色和绿色格子没有被占且没有被禁用（当然当前格本身也不能被禁用）：

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/py5hmey2.webp)

这一步判断可以简单地用掩码实现。为了方便下面的转移，这里的掩码也把当前格子包括进去了。

```cpp
unsigned mu=3u|(3u<<m)|(3u<<(2*m)); // 竖
unsigned ml=(7u<<(m-1))|(7u<<(2*m-1)); // 横
```

对于是否被禁用的判断直接查数组即可。

然后对于转移，可以直接复用掩码，原来的状态或上掩码就可以变成转移后的状态，然后还要把没用的一位右移出去。

![image.png](https://cdn.luogu.com.cn/upload/image_hosting/8rkniv3d.webp)

当然，如果每处理一个格子都枚举全部 $2^{2m+1}$ 个状态肯定是不行的。我们发现状态中有大量的二进制位相互依赖，所以猜测实际有用的状态数远远不到 $2^{2m+1}$。

于是改用 `unordered_map` 维护，发现[跑得飞快](https://www.luogu.com.cn/record/308976347)。

我们把无禁用格子的情况下处理完每个格子的状态数量打个表出来就会发现实际上每个格子只有 $2000$ 多种状态是真正有用的。

实现方面要注意的就是跨行转移，可以特判跨行，或者由于这部分在 `j==1` 时处理，可以把第 $0$ 行和第 $0$ 列标记为禁用以防止错误转移。我这里采用的是后者。

:::success[代码]
```cpp
#include<bits/stdc++.h>
using namespace std;
using uns=unsigned;
int n,m;
bool ban[155][15];
#define can_up(x,y) !(ban[x][y]||ban[x][y-1]||ban[x-1][y]||ban[x-1][y-1]||ban[x-2][y]||ban[x-2][y-1])
#define can_left(x,y) !(ban[x][y]||ban[x][y-1]||ban[x][y-2]||ban[x-1][y]||ban[x-1][y-1]||ban[x-1][y-2])
void ckmax(int& x,int y){
    x=max(x,y);
}
int main(){
    cin>>n>>m;
    uns mu=3u|(3u<<m)|(3u<<(2*m)); // 竖
    uns ml=(7u<<(m-1))|(7u<<(2*m-1)); // 横
    memset(ban,1,sizeof(ban[0]));
    for(int i=1;i<=n;i++)ban[i][0]=true;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            char ch;
            cin>>ch;
            ban[i][j]=(ch=='1');
        }
    }
    unordered_map<uns,int>dp,dpl;
    dpl[0]=0;
    for(int i=1;i<=n;i++){
        for(int j=1;j<=m;j++){
            // cerr<<dpl.size()<<'\n'; // 打表用
            for(auto&[sta,val]:dpl){
                ckmax(dp[sta>>1],val);
                if(!(sta&mu)&&can_up(i,j)){
                    ckmax(dp[(sta|mu)>>1],val+1);
                }
                if(!(sta&ml)&&can_left(i,j)){
                    ckmax(dp[(sta|ml)>>1],val+1);
                }
            }
            dpl.clear();
            dpl.swap(dp);
        }
    }
    int ans=0;
    for(auto&[sta,val]:dpl){
        ans=max(ans,val);
    }
    cout<<ans;
}
```

:::

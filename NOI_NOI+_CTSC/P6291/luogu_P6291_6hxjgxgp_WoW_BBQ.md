这题目神了。

我们一拿到手就知道这题是 **构造** 一个回路，然后呢？

注意到题目中 $n=5$ 给了 $20$ 分，引导我们不妨暴搜试一下。

然后这是 $n=5$ 的结果之一：

```
1 20 17 25 12 
9 4 14 22 7 
18 24 11 19 16 
2 21 8 3 13 
10 5 15 23 6 
```

其中起点为 $(1,1)$，终点为 $(1,4)$。

我们可以在代码中选择不同的起点终点。

:::info[暴搜代码]
#include<bits/stdc++.h>
#define ll long long
#define pii pair<ll,ll>
#define db double
using namespace std;
ll fl,vis[6][6],ax[8]={3,2,0,-2,-3,-2,0,2},ay[8]={0,2,3,2,0,-2,-3,-2},b=5;
ll sx=1,sy=5,ex=2,ey=2;//起点，终点
inline void dfs(ll dep,ll x,ll y){
    if(fl)return ;
    if(dep==b*b+1&&x==ex&&y==ey){//一个 5*5的网格中被覆盖了多少个点，是否以指定终点结束。
        for(int i=1;i<=b;i++){
            for(int j=1;j<=b;j++){
                cout<<vis[i][j]<<" ";
            }cout<<"\n";
        }fl=1;
        return ;
    }for(int i=0;i<8;i++){
        ll xx=x+ax[i],yy=y+ay[i];
        //if(xx==aa&&yy==bb)continue;//aa,bb是你要不过的点。
        if((xx>=1&&xx<=b&&yy>=1&&yy<=b&&!vis[xx][yy])){
            vis[xx][yy]=dep;
            dfs(dep+1,xx,yy);
            vis[xx][yy]=0;
        }
    }return ;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    vis[sx][sy]=1;
    dfs(2,sx,sy);
	return 0;
}
:::

题目中说 $n$ 是 $5$ 的倍数，我们依此考虑，将一个大网格分成由 $5\times5$ 网格为单位组成的网格。

如下：
![](https://cdn.luogu.com.cn/upload/image_hosting/pmntwiu4.png)

然后我们只需要考虑在 $5\times5$ 网格之间遍历网格了，即将问题化简成：给你一个边长 $\lfloor \frac{n}{5}\rfloor$ 的网格，允许你向八连通的格子走，让你求出方案。

这个问题有许多解法，这里给出一种好写的奇偶分讨写法：

若 $2\mid n$，我们先走第一列走到底，然后一行一行蛇形覆盖右边即可。

如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/3q306htu.png)

$2\nmid n$ 时，就将最后两行蛇形覆盖的策略修改一下。

变成这样：
![](https://cdn.luogu.com.cn/upload/image_hosting/v2sr4yvs.png)

这个是大概的策略。

特别的，$n=10$ 时不适用，输出样例即可。

$n=5$ 时不适用，输出打出的表即可。

接下来预处理 $5\times5$ 网格的不同起点终点的方案。

比如你要从上面一个 $5\times5$ 的网格中走到下面的一个。

![](https://cdn.luogu.com.cn/upload/image_hosting/4n4inaj6.png)

那么你以起点为 $(1,1)$，终点为 $(3,1)$ 预处理 $5\times5$ 的网格覆盖即可，这样下一步又能跳到下面网格的 $(1,1)$。

代码实现见上面的暴搜。

我们对于向不同方向的 $5\times 5$ 网格转移，都需要预处理。

![](https://cdn.luogu.com.cn/upload/image_hosting/qljle8g3.png)

这种是以 $(1,1)$ 为起点，$(1,3)$ 为终点遍历网格。

![](https://cdn.luogu.com.cn/upload/image_hosting/5eb9fhw3.png)

这种从图中右下角 $5\times5$ 网格中的 $(1,3)$ 到右上角的网格发现不能到 $(1,1)$，我们不妨到 $(4,5)$，然后预处理以 $(4,5)$ 为起点，$(1,3)$ 为终点遍历网格。

![](https://cdn.luogu.com.cn/upload/image_hosting/xetz4uvm.png)

这种是以 $(1,5)$ 为起点，$(1,3)$ 为终点遍历网格。

然后在倒数两排前循环往复就可以了。

对于 $2\mid n$，我们在第一个（最左上角）的 $5\times5$ 网格中空出 $(1,4)$ 不走，最后回来时走。

然后将其右边一个 $5\times5$ 网格的终点设置成 $(1,2)$ 即可。

对于 $2\nmid n$，我们发现多出了一种子结构：

![](https://cdn.luogu.com.cn/upload/image_hosting/mb7lkc6i.png)

我们将这种向上走的起点和终点与上面保持一致，向下走的格子遍历就以 $(1,5)$ 为起点，$(4,3)$ 为终点遍历网格，可以保证网格转移。

对于最后的地方：

![](https://cdn.luogu.com.cn/upload/image_hosting/xg2kknz7.png)

我们提前空出第一个（最左上角）的 $5\times5$ 网格中的 $(3,3)$、$(5,5)$，然后将其右下角的网格终点设置成 $(2,2)$ 即可。

然后就做完了。
:::info[好长的代码]
```cpp
#include<bits/stdc++.h>
#define ll long long
#define pii pair<ll,ll>
#define db double
using namespace std;
ll n,cnt;
ll pr[25]={1,7,15,0,20,10,4,22,9,17,24,13,19,6,14,2,8,16,3,21,11,5,23,12,18};//(偶左上)1 1->3 1，空出 (1,4)
ll prx[25]={1,11,17,4,12,8,20,14,9,19,23,5,0,22,16,2,10,18,3,13,7,21,15,6,0};//(奇左上)1 1->3 1，空出 (3,3),(5,5)
ll pr1[25]={1,9,15,4,10,17,22,12,7,21,25,5,19,24,14,2,8,16,3,11,18,23,13,6,20};//1 1->3 1
ll pr2[25]={1,22,25,4,10,17,14,8,20,15,24,5,11,23,6,2,21,16,3,9,18,13,7,19,12};//1 1->1 3
ll pr3[25]={12,3,25,13,2,18,15,10,5,16,24,7,20,23,8,11,4,17,14,1,19,22,9,6,21};//4 5->1 3
ll pr4[25]={10,22,25,7,1,17,14,3,20,15,24,6,11,23,5,9,21,16,8,2,18,13,4,19,12};//1 5->1 3
ll pr5[25]={16,25,6,15,1,22,19,3,23,20,7,14,11,8,5,17,24,21,18,2,12,9,4,13,10};//1 5->1 2
ll pr6[25]={19,9,6,16,1,12,23,3,11,24,7,15,20,8,5,18,10,25,17,2,13,22,4,14,21};//1 5->4 3
ll pr7[25]={17,9,6,14,1,20,25,3,11,22,7,13,18,8,5,16,10,21,15,2,19,24,4,12,23};//1 5->2 2
ll k[105]={0,1,52,29,8,51,28,9,50,37,16,85,95,59,86,94,66,87,93,65,88,40,19,100,39,18,76,38,17,77,49,2,53,30,7,58,27,10,89,36,15,84,96,60,75,99,67,72,92,64,71,41,20,82,44,23,90,45,24,78,48,3,54,31,6,57,26,11,68,35,14,83,97,61,74,98,62,73,91,63,70,42,21,81,43,22,80,46,25,79,47,4,55,32,5,56,33,12,69,34,13};//n=10 特判
ll kk[30]={0,1,20,17,25,12,9,4,14,22,7,18,24,11,19,16,2,21,8,3,13,10,5,15,23,6};//n=5 特判
ll ans[1005][1005];
inline void pu(ll p[],ll x,ll y,ll k){
    for(int i=1;i<=5;i++){
        for(int j=1;j<=5;j++){
            ans[(x-1)*5+i][(y-1)*5+j]=p[(i-1)*5+j-1]+cnt;
        }
    }cnt+=k;
    return ;
}
inline void solve1(){
    pu(pr,1,1,24);
    for(int i=2;i<n;i++)pu(pr1,i,1,25);
    for(int i=1;i<=n;i++)pu(pr2,n,i,25);
    for(int i=n-1;i>=3;i-=2){
        pu(pr3,i,n,25);
        for(int j=n-1;j>=2;j--)pu(pr4,i,j,25);
        pu(pr3,i-1,2,25);
        for(int j=3;j<=n;j++)pu(pr2,i-1,j,25);
    }
    pu(pr3,1,n,25);
    for(int j=n-1;j>=3;j--)pu(pr4,1,j,25);
    pu(pr5,1,2,25);
    ans[1][4]=n*n*25;//记得最后填进去
    return ;
}
inline void solve2(){
    pu(prx,1,1,23);
    for(int i=2;i<n;i++)pu(pr1,i,1,25);
    for(int i=1;i<=n;i++)pu(pr2,n,i,25);
    for(int i=n-1;i>=3;i-=2){
        pu(pr3,i,n,25);
        for(int j=n-1;j>=2;j--)pu(pr4,i,j,25);
        pu(pr3,i-1,2,25);
        for(int j=3;j<=n;j++)pu(pr2,i-1,j,25);
    }
    for(int j=n;j>=3;j--){
        if(j%2){
            pu(pr3,2,j,25);
            pu(pr3,1,j,25);
        }else{
            pu(pr6,1,j,25);
            pu(pr6,2,j,25);
        }
    }pu(pr6,1,2,25);
    pu(pr7,2,2,25);
    ans[5][5]=n*25*n-1;
    ans[3][3]=n*n*25;//这里和上面一样
    return ;
}
int main(){
	ios::sync_with_stdio(0);
	cin.tie(0);
    cin>>n;n/=5;
    if(n==2){
        for(int i=1;i<=10;i++){
            for(int j=1;j<=10;j++)cout<<k[(i-1)*10+j]<<" ";
            cout<<"\n";
        }return 0;
    }if(n==1){
        for(int i=1;i<=5;i++){
            for(int j=1;j<=5;j++)cout<<kk[(i-1)*5+j]<<" ";
            cout<<"\n";
        }return 0;
    }
    if(n%2==0)
        solve1();
    else solve2();
    for(int i=1;i<=n*5;i++){
        for(int j=1;j<=n*5;j++)cout<<ans[i][j]<<" ";
        cout<<"\n";
    }
	return 0;
}
```
:::

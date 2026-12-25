定义角点为整个矩形左上右上左下右下四个点。

根据贡献计算方法，在已经放了 $k$ 个的点上移出一个动物的损失是 $k-1$，移入一个的收益是 $k$。也就是说如果在两个点之间移动一个动物，假如移出点原来有 $a$ 个，移入点原来有 $b$ 个，那么如果 $a<b+1$，即 $a \leq b$，那么这次移动的净收益是正的。

引理 1：在最优解中，同种动物一定会全部放在一个点上。

>证明：如果放在多个点上，把其他点上的动物全都移到当前所有类型的动物总和最大的点上一定更优。因为每移动一个，移出的点损失的收益都小于移入的点获得的收益。

引理 2：存在一种方法（可能不是最优方案，但是是可行方案）只在两个矩形角上的点上放置所有动物。

>证明：如果取两个对角线上的角点，如果要同时讨厌这两个点讨厌的面积将会是整个矩形，但是题面保证严格包含于 $X \times Y$ 的矩形。

引理 3：存在一种全局最优解，只在最多 3 个点上放置，其中最多有一个非角点。

>证明：如果在三个角点上放，由引理 2，这三个角点可以合并成两个。
>
>然后考虑如果只在两个角点上放可能会漏掉些什么。
>
>假设选择的两个角点上分别放了 $a$ 个和 $b$ 个，如果有一种方法选择一个非角点上可以放超过 $max(a,b)$ 个那么就有可能更优。如果少于 $max(a,b)$ 一定不优，因为假如一个一个移动，把每次的损失和收益分别排序，每个损失总是不低于对应的收益。
>
>如果选择了两个非角点，比如说下面这样。
>
>![](https://cdn.luogu.com.cn/upload/image_hosting/njifwkjc.png)
>
>如果 $P$ 和 $Q$ 可以合并，那么显然直接合并更优。
>
>如果不能合并了，那么说明 $Q$ 不喜欢的区域包含 $P$ 但是不包含 $Q$，我们把 $Q$ 向与 $P$ 相反的方向移动到角点上，一定可以，就像这样。
>
>![](https://cdn.luogu.com.cn/upload/image_hosting/1zs1l36q.png)
>
>如果移到的点原来就有，引理成立。否则由引理 2，可以把三个点合并，仍然成立，证明完毕。

之后写代码就很容易了。因为恰当地选择最多三个点点，一定有一种排列方法使得按顺序进行以下贪心，得到的答案正确：

> 每次考虑所有还未确定的动物，把所有可能的动物全都塞到目前考虑的点上。

理由是我们选择最优解选择的点，贪心顺序定为按最优解中数量从大到小排序，如果把目前可能放置的动物移到之后一定更差。

:::success[]

```cpp
#include <bits/stdc++.h>
using namespace std;
int n,x,y;
long long d[16][1005][1005];
bool flag[16];
void add(int index,int lx,int ly,int rx,int ry,int k)
{
    d[index][lx][ly]+=k;
    d[index][lx][ry+1]-=k;
    d[index][rx+1][ly]-=k;
    d[index][rx+1][ry+1]+=k;
}
int A[16],X[16],Y[16];
int main()
{
    ios::sync_with_stdio(false);
    cin.tie(0);
    cin>>n>>x>>y;
    for(int i=1;i<=n;i++)
    {
        int lx,ly,rx,ry,c;
        cin>>lx>>ly>>rx>>ry>>c;
        int status=0;
        if(lx==1&&ly==1) status|=1;
        if(lx==1&&ry==y) status|=2;
        if(rx==x&&ly==1) status|=4;
        if(rx==x&&ry==y) status|=8;
        add(status,1,1,x,y,c);
        add(status,lx,ly,rx,ry,-c);
        A[status]+=c;
    }
    X[1]=1,Y[1]=1,X[2]=1,Y[2]=y,X[4]=x,Y[4]=1,X[8]=x,Y[8]=y;
    for(int p=0;p<=15;p++)
        for(int i=1;i<=x;i++)
            for(int j=1;j<=y;j++)
                d[p][i][j]+=d[p][i-1][j]+d[p][i][j-1]-d[p][i-1][j-1];
    long long ans=0;
    //两个角 
    for(int i:{1,2,4,8})
        for(int j:{1,2,4,8})
        {
        	if(X[i]==X[j]&&Y[i]==Y[j]) continue;
            int a=0,b=0,c=0;
            for(int x=0;x<=15;x++)
            {
                if(!(x&i)) a+=A[x];
                if(!(x&j)) b+=A[x];
                if(!(x&i)&&!(x&j)) c+=A[x];
            }
            if(a<b) a-=c;
            else b-=c;
            ans=max(ans,1ll*a*(a-1)/2+1ll*b*(b-1)/2);
        }
    //一个其他点 
    for(int i=1;i<=x;i++)
        for(int j=1;j<=y;j++)
        {
        	if(i==1&&j==1) continue;
        	if(i==1&&j==y) continue;
        	if(i==x&&j==1) continue;
        	if(i==x&&j==y) continue;
        	//只有一个其他点 
            int sum=0;
            for(int x=0;x<=15;x++)
                sum+=d[x][i][j];
            ans=max(ans,1ll*sum*(sum-1)/2);
            //一个其他点和两个角 
            for(int a:{1,2,4,8})
                for(int b:{1,2,4,8})
                {
                	if(X[a]==X[b]&&Y[a]==Y[b]) continue;
                    int u=0,v=0,c=0;
                    for(int x=0;x<=15;x++)
                    {
                        if(!(x&a)) u+=A[x]-d[x][i][j];
                        if(!(x&b)) v+=A[x]-d[x][i][j];
                        if(!(x&a)&&!(x&b)) c+=A[x]-d[x][i][j];
                    }
                    if(u<v) u-=c;
                    else v-=c;
                    ans=max(ans,1ll*sum*(sum-1)/2+1ll*u*(u-1)/2+1ll*v*(v-1)/2);
                }
            //一个其他点和一个角 
            for(int a:{1,2,4,8})
            {
                int u=0;
                for(int x=0;x<=15;x++)
                    if(!(x&a))
                        u+=A[x]-d[x][i][j];
                ans=max(ans,1ll*sum*(sum-1)/2+1ll*u*(u-1)/2);
            }
        }
    cout<<ans;
    return 0;//完结撒花
}

//加油

//会赢的
```

:::

构造好题，但是情况有点多，赛后发现队友的构造我写挂了所以没过。

首先排列没有任何作用，可以给图重新标号使得最终排列为 $1,2,\cdots,n$，所以钦定排列为 $1,2,\cdots,n$。

然后容易发现 $a_1\ge1,a_2\ge1$ 时的构造：

先连一条长度为 $a_1+1$ 的链，然后把 $a_1+2\cdots a_2+1$ 挂到 $a_1$ 上，然后剩下的点轮流挂到 $a_1+1$ 和 $a_1$ 上即可。

大概这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/yskx4v9k.webp)

这明显不是所有可行的情况 ~~交上去 WA 了~~。


然后我们发现 $a_2=0，a_1\ge2$ 时小幅度修改一下就对了，大概就是把挂在 $a_1+1$ 上的点挂到 $a_1-1$ 上去。

大概这样：

![](https://cdn.luogu.com.cn/upload/image_hosting/lwhyx5zd.webp)

然后我们由上面的所有构造发现只要构造出 $8$ 个点的情况就容易扩展到 $n\ge8$ 个点的情况，加点是容易的，于是开始分讨。

发现 $a_2=0,a_1=1$ 的时候也能构造，如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/e7w81oic.webp)

然后考虑 $a_1=0$ 的所有情况。

首先 $a_2=n-1$ 的情况显然是不行的，二分图染色容易说明。

然后剩下的情况 $a_3\ge1$，我们继续分讨。

这里没有什么道理，强行构造就好了。

$a_2\ge2$ 的情况一种构造如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/e9jrjx6n.webp)

这里只有 $4$ 个点是因为 $a_2,a_3$ 不确定，$5,6,7,8$ 的位置会随 $a_2,a_3$ 而变化，但是都是通过在这个小结构上挂点实现的。

$a_2=1$ 的情况一种构造如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/gc51752w.webp)

$a_2=0$ 的情况一种构造如图：

![](https://cdn.luogu.com.cn/upload/image_hosting/ui1typfl.webp)

:::success[code]
```
#include<bits/stdc++.h>
#define ll long long
#define lowbit(x) (x&-x)
using namespace std;
ll T,n,a1,a2,a3;
struct _
{
    ll u,v;
};
vector<_>vec;
void run()
{
    vec.clear();
    cin>>n>>a1>>a2>>a3;
    if(a1>=1&&a2>=1)
    {
        for(ll i = 1;i<=a1;i++)
        {
            vec.push_back({i,i+1});
        }
        for(ll i = 1;i<=a2;i++)
        {
            vec.push_back({a1,i+a1+1});
        }
        for(ll i = 1;i<=a3;i++)
        {
            vec.push_back({a1+(i&1),i+a1+a2+1});
        }
    }
    else if(a2 == 0&&a1>1)
    {
        for(ll i = 1;i<=a1;i++)
        {
            vec.push_back({i,i+1});
        }
        for(ll i = a1+2;i<=n;i++)
        {
            vec.push_back({a1-1+((i-a1-2)&1),i});
        }
    }
    else if(a2 == 0&&a1==1)
    {
        vec.push_back({1,2});
        vec.push_back({1,6});
        vec.push_back({6,3});
        vec.push_back({1,4});
        vec.push_back({2,5});
        for(ll i = 7;i<=n;i++)
        {
            vec.push_back({(1+(i&1)),i});
        }
    }
    else if(a3>=1)
    {
        if(a2>1)
        {
            vec.push_back({1,3});
            vec.push_back({2,4});
            vec.push_back({1,4});
            for(ll i = 5;i<=a2+2;i++)
            {
                vec.push_back({1,i});
            }
            for(ll i = a2+3;i<=n;i++)
            {
                vec.push_back({1+((i-a2-2)&1)*2,i});
            }
        }
        else if(a2 == 1)
        {
            vec.push_back({1,3});
            vec.push_back({3,8});
            vec.push_back({8,2});
            vec.push_back({2,4});
            vec.push_back({8,5});
            vec.push_back({2,6});
            vec.push_back({4,7});
            for(ll i = 9;i<=n;i++)
            {
                vec.push_back({1+((i-1)&1)*2,i});
            }
        }
        else if(a2 == 0)
        {
            vec.push_back({1,8});
            vec.push_back({5,8});
            vec.push_back({2,5});
            vec.push_back({3,8});
            vec.push_back({1,4});
            vec.push_back({1,6});
            vec.push_back({4,7});
            for(ll i = 9;i<=n;i++)
            {
                vec.push_back({2+((i-1)&1)*3,i});
            }
        }
    }
    else
    {
        cout<<"-1\n";
        return;
    }
    for(_ e:vec)
    {
        cout<<e.u<<' '<<e.v<<'\n';
    }
    for(ll i = 1;i<=n;i++)cout<<i<<' ';
    cout<<'\n';
}
int main()
{
    ios::sync_with_stdio(0);
    cin.tie(0);
    cin>>T;
    while(T--)run();
}
```
:::

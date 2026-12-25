## 前言

提供一个非常优雅的做法。

翻题的时候发现这题之前我模拟赛场切过。

云浅还是太权威了。

## Solution

首先固定排列为 $1, 2, 3, \ldots, n$，不影响答案。

考虑增量构造，在原本已满足要求的树上增加节点来满足新的约束。

注意到我们一旦构造出一条包含 $3$ 个点，且当前编号最大的点在这个链的一端的情况时，后面的所有点都可以很简单地增量得到，且也能保证新的点同样在链的一端。

具体地，维护链为 $x-y-z$，当前编号最大的是 $z$，设下一个点为 $w$：

 - 若 $\operatorname{dis}(w, z) = 1$，接到 $z$ 后面即可，链变成 $y-z-w$。
 - 若 $\operatorname{dis}(w, z) = 2$，接到 $y$ 上即可，链变成 $z-y-w$。
 - 若 $\operatorname{dis}(w, z) = 3$，接到 $x$ 上即可，链变成 $y-x-w$。

有了增量，肯定要找一些初始就合法的构造才能进行增量。

所以我们考虑找一些基本骨架，即仅使用尽可能小的 $a_1,a_2,a_3$ 使得树合法，且能继续增量。

---

### $(1, 1, 0)$

我们能使用一个距离为 $1$ 的点对，一个距离为 $2$ 的点对构造出 $3-1-2$，编号最大的 $3$ 在链的一端，且显然符合限制。

### $(1, 0, 4)$

我们能使用一个距离为 $1$ 的点对，四个距离为 $3$ 的点对构造出下面的树：

:::align{center}

![](https://cdn.luogu.com.cn/upload/image_hosting/qia6jppe.webp)

:::

可以手动数一下，同样符合要求，且 $6$ 号点在 $4-1-6$ 的链端点。

### $(0, 1, 5)$

我们能使用一个距离为 $2$ 的点对，五个距离为 $3$ 的点对构造出下面的树：

:::align{center}

![](https://cdn.luogu.com.cn/upload/image_hosting/9dbzfc6c.webp)

:::

容易发现符合要求。

### $(0, 2, 1)$

我们能使用两个距离为 $2$ 的点对，一个距离为 $3$ 的点对构造出 $2-4-1-3$。

### $(2, 0, 0)$

我们能使用两个距离为 $1$ 的点对构造出 $1-2-3$，这个是显然的。

### $(0, 0, 7)$

听说有不少人漏掉了这个？

实际上这一组是有解的，如下图：

:::align{center}

![](https://cdn.luogu.com.cn/upload/image_hosting/4wsasuiw.webp)

:::

这是一个蝴蝶形（我场上的叫法），数一下也能发现确实所有编号相邻的点对之间的距离都是 $3$。

---

总计六种没有被其他情况偏序的构造，都是我赛时打表打出来的。

下面简单说一下为什么只有这六种。

注意到如果 $\operatorname{dis} = 1$ 的点对不小于两个，那么显然可以直接使用 $(2, 0, 0)$，这是结构最简单的骨架。

所以所有 $\operatorname{dis} = 1$ 点对需求大于 $2$ 的都可以使用 $(2, 0, 0)$ 为骨架进行构造，所以接下来只考虑小于 $2$ 的。

若 $\operatorname{dis} = 1$ 点对需求为 $1$，则同样有一个很显然的骨架 $(1, 1, 0)$，也就是这种情况只要要求有一个 $\operatorname{dis} = 2$ 的点对，它就能被覆盖到。

所以考虑 $\operatorname{dis} = 2$ 要求 $0$ 个的情况，打表能构造出的 $\operatorname{dis} = 3$ 的点对最小就是 $4$，对应骨架 $(1, 0, 4)$。

---

然后就是不存在 $\operatorname{dis} = 1$ 的点对的情况，显然全是 $\operatorname{dis} = 2$ 是无解的，可以通过二分图染色证明。

假设 $\operatorname{dis} = 2$ 要求为 $0$，打表能打出来骨架 $(0, 0, 7)$。

接下来我们逐步减小 $\operatorname{dis} = 3$ 的点对数量，我们发现当 $\operatorname{dis} = 3$ 点对数为 $1$ 时，有骨架 $(0, 2, 1)$，这就是最小的构造了。

除此之外所有的情况，要么被这六种骨架包含，要么不被其中任意一个包含，而后者无解。

## Code

:::success[代码]
```cpp
#include<bits/stdc++.h>
#define inf 0x3f3f3f3f
#define infll 0x3f3f3f3f3f3f3f3fll
#define uint unsigned int
#define ulong unsigned long
using namespace std;

int n;
int a[4];

// 1 1 0
// 1 0 4
// more 1 is unacceptable and 2 the number of 2, 4 the number of 3 is minimum.

// 0 1 5
// 0 2 1

// 2 0 0
// 0 0 7

bool check_no_solution(){
    if(a[1]>=1&&a[2]>=1) return false;
    if(a[1]>=1&&a[3]>=4) return false;
    
    if(a[2]>=1&&a[3]>=5) return false;
    if(a[2]>=2&&a[3]>=1) return false;
    
    if(a[1]>=2) return false;
    if(a[3]>=7) return false;
    return true;
}

vector<pair<int,int> > g;
deque<int> sp;

int getbase(){
    if(a[1]>=1&&a[2]>=1){ // 1 1 0
        g.push_back({2,1});
        g.push_back({1,3});
        a[1]-=1,a[2]-=1;
        sp={2,1,3};
        return 4;
    }
    if(a[1]>=1&&a[3]>=4){ // 1 0 4
        g.push_back({1,2});
        g.push_back({1,6});
        g.push_back({1,4});
        g.push_back({2,5});
        g.push_back({3,6});
        a[1]-=1,a[3]-=4;
        sp={4,1,6};
        return 7;
    }
    if(a[2]>=1&&a[3]>=5){ // 0 1 5
        g.push_back({1,7});
        g.push_back({7,2});
        g.push_back({7,4});
        g.push_back({1,5});
        g.push_back({1,3});
        g.push_back({3,6});
        a[2]-=1,a[3]-=5;
        sp={3,1,7};
        return 8;
    }
    if(a[2]>=2&&a[3]>=1){ // 0 2 1
        g.push_back({1,3});
        g.push_back({1,4});
        g.push_back({2,4});
        a[2]-=2,a[3]-=1;
        sp={3,1,4};
        return 5;
    }
    if(a[1]>=2){ // 2 0 0
        g.push_back({1,2});
        g.push_back({2,3});
        a[1]-=2;
        sp={1,2,3};
        return 4;
    }
    if(a[3]>=7){ // 0 0 7
        g.push_back({7,4});
        g.push_back({4,1});
        g.push_back({1,6});
        g.push_back({2,5});
        g.push_back({5,8});
        g.push_back({8,3});
        g.push_back({1,8});
        a[3]-=7;
        sp={4,1,8};
        return 9;
    }
    return -1;
}

int main(){
    cin.tie(0)->sync_with_stdio(false);
    
    int T;cin>>T;
    while(T--){
        cin>>n>>a[1]>>a[2]>>a[3];
        if(check_no_solution()){
            cout<<"-1\n";
            continue;
        }
        
        int idx=getbase();
        
        while(a[1]--){
            g.push_back({sp[2],idx});
            sp.pop_front(),sp.push_back(idx);
            idx++;
        }
        
        while(a[2]--){
            g.push_back({sp[1],idx});
            deque<int> nw={sp[2],sp[1],idx};
            sp.swap(nw);
            idx++;
        }
        
        while(a[3]--){
            g.push_back({sp[0],idx});
            deque<int> nw={sp[1],sp[0],idx};
            sp.swap(nw);
            idx++;
        }
        
        for(auto it:g){
            int x=it.first,y=it.second;
            cout<<x<<" "<<y<<"\n";
        }
        for(int i=1;i<=n;i++) cout<<i<<" \n"[i==n];
        
        g.clear();
    }
    
    # ifdef KarmaticEnding
    cerr<<"\nUsed time: "<<clock()*1.0/CLOCKS_PER_SEC<<"s.\n";
    # endif
    return 0;
}
```
:::

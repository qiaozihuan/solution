# 基础思路

看到题目显然想到二分。

那么问题来了，如何找到坏掉的灯泡？

显然，要让它与众不同，所以先进行一次 $[1, n]$ 区间上的**取反**。这个时候就可以通过**查询**操作，比较区间内**亮的**灯泡的总数和区间长度，二分出这个与众不同的灯泡的位置。

这个时候有三种情况：

1. 两个坏掉的灯泡都没有**取反**。直接二分左右两个端点，选出一个最小的区间，使区间内恰好包含两个**暗的**灯泡。可以发现区间的两个端点就是两个坏掉的灯泡。

   二分一个端点需要 $\log n$ 次操作，加上一次**取反**和一次**查询**，总共是 $2 \log n + 2$ 次操作。因为 $n \leq 500$，所以最多进行 $20$ 次操作。

2. 两个坏掉的灯泡都进行了**取反**。因为“损坏的灯泡不会连续两次取反”，所以再进行一次 $[1, n]$ 区间上的**取反**。现在所有好的灯泡都是**暗的**，而坏掉的两个灯泡都是**亮的**。处理方式同上（区间包含两个**亮的**灯泡）。

   这种情况因为比上一种多了一次**取反**，所以最多进行 $21$ 次操作。

3. 一个灯泡进行了**取反**，而另一个没有。可以先花 $\log n$ 次**查询**，找出第一个灯泡（没有进行**取反**的灯泡，现在是**暗的**）。

   这个时候考虑第二个灯泡，它进行了**取反**。再进行一次 $[1, n]$ 上的**取反**，这时候应该大部分灯泡是**暗的**，而第二个灯泡是**亮的**。可以直接二分查找。吗？

   注意到这个时候第一个灯泡可能也被点亮了，所以**取反**过后再对区间 $[1, n]$ 进行一次**查询**，判断第一个灯泡是否被点亮：

       如果没有点亮，直接进行二分；

       如果点亮了，可以用到我们一开始求出的第一个灯泡的位置。
       每次二分时，判断第一个灯泡是否在当前的查询区间。
       这样就可以确定：如果第二个灯泡不在这个区间内，这个区间应该有多少个亮的灯泡。

:::info[Code]

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

int t,n;

int main(){
    cin>>t;
    while(t--){
        cin>>n;
        int l=1,r=n;
        int r1;
        cout<<"1 1 "<<n<<endl;
        cout<<"2 1 "<<n<<endl;
        cin>>r1;
        int L,R;
        if(r1==n){
            cout<<"1 1 "<<n<<endl;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int ret;
                cout<<"2 1 "<<mid<<endl;
                cin>>ret;
                if(ret==2)
                    r=mid;
                else
                    l=mid+1;
            }
            R=l;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                if((l+r)&1)
                    mid++;
                int len=mid-l+1;
                int ret;
                cout<<"2 "<<mid<<" "<<n<<endl;
                cin>>ret;
                if(ret==2)
                    l=mid;
                else
                    r=mid-1;
            }
            L=l;
        }
        else if(r1==n-1){
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int len=mid-l+1;
                int ret;
                cout<<"2 "<<l<<" "<<mid<<endl;
                cin>>ret;
                if(ret!=len)
                    r=mid;
                else
                    l=mid+1;
            }
            L=l;
            cout<<"1 1 "<<n<<endl;
            int r2;
            cout<<"2 1 "<<n<<endl;
            cin>>r2;
            if(r2==1){
                l=1,r=n;
                while(l<r){
                    int mid=(l+r)>>1;
                    int ret;
                    cout<<"2 "<<l<<" "<<mid<<endl;
                    cin>>ret;
                    if(ret)
                        r=mid;
                    else
                        l=mid+1;
                }
                R=l;
            }
            else{
                l=1,r=n;
                while(l<r){
                    int mid=(l+r)>>1;
                    int ret;
                    cout<<"2 "<<l<<" "<<mid<<endl;
                    cin>>ret;
                    if(ret-(l<=L&&L<=mid))
                        r=mid;
                    else
                        l=mid+1;
                }
                R=l;
            }
        }
        else{
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int ret;
                cout<<"2 1 "<<mid<<endl;
                cin>>ret;
                if(ret==mid-2)
                    r=mid;
                else
                    l=mid+1;
            }
            R=l;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                if((l+r)&1)
                    mid++;
                int len=mid-l+1;
                int ret;
                cout<<"2 "<<mid<<" "<<n<<endl;
                cin>>ret;
                if(ret==n-mid-1)
                    l=mid;
                else
                    r=mid-1;
            }
            L=l;
        }
        cout<<"3 "<<L<<" "<<R<<endl;
    }
    return 0;
}
```

[95 pts](https://www.luogu.com.cn/record/243282888)

:::

但是注意到一个问题：

我们在这里已经进行了 $2 \log n + 4$ 次操作，最多可以达到 $22$ 次操作，所以无法得到 $100 pts$。

完啦！

# 全都不会做

![全都不会做](https://cdn.luogu.com.cn/upload/image_hosting/cpyf6x60.png)

~~于是转身向 D 题走去~~

~~不会 D 题，被**组合数学**创飞了。~~

# 优化

对于**第三种情况**，可以取消第二次**取反**后对区间 $[1, n]$ 的**查询**。

依旧参考上面的做法，每次判断第一个灯泡是否在当前二分的**查询**区间内。

注意我们这里并不知道第一个灯泡是否是**亮的**。所以直接转移阵线，我们去二分另一半的区间，问题就解决了。（注意这里因为各人的二分写法不同，可能会有一些细节需要处理）

具体来说，二分的两个端点是 $l, r$，如果你默认的**查询**区间是 $[l, mid]$，这个时候你发现第一个灯泡在你的区间里，你为了避免第一个灯泡的不确定性，直接去**查询** $[mid + 1, r]$。（避其锋芒这一块）

# 终于

费尽千辛万苦，终于把 $2 \log n + 4$ 的解法优化到了 $2 \log n + 3$！

$n \leq 500$，$2 \log n + 3 \leq 21$！

> 你会获得：$x \leq 21$，$100 \%$ 的分数。

全体起立！

:::success[Code]

```cpp line-numbers
#include<bits/stdc++.h>
using namespace std;

int t,n;

int main(){
    cin>>t;
    while(t--){
        cin>>n;
        int l=1,r=n;
        int r1;
        cout<<"1 1 "<<n<<endl;
        cout<<"2 1 "<<n<<endl;
        cin>>r1;
        int L,R;
        if(r1==n){
            cout<<"1 1 "<<n<<endl;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int ret;
                cout<<"2 1 "<<mid<<endl;
                cin>>ret;
                if(ret==2)
                    r=mid;
                else
                    l=mid+1;
            }
            R=l;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                if((l+r)&1)
                    mid++;
                int len=mid-l+1;
                int ret;
                cout<<"2 "<<mid<<" "<<n<<endl;
                cin>>ret;
                if(ret==2)
                    l=mid;
                else
                    r=mid-1;
            }
            L=l;
        }
        else if(r1==n-1){
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int len=mid-l+1;
                int ret;
                cout<<"2 "<<l<<" "<<mid<<endl;
                cin>>ret;
                if(ret!=len)
                    r=mid;
                else
                    l=mid+1;
            }
            L=l;
            cout<<"1 1 "<<n<<endl;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int ret;
                if(L==mid){
                    if(l==mid){
                        l=mid+1;
                        continue;
                    }
                    cout<<"2 "<<l<<" "<<mid-1<<endl;
                    cin>>ret;
                    if(ret)
                        r=mid-1;
                    else
                        l=mid+1;
                }
                else if(l<=L&&L<mid){
                    cout<<"2 "<<mid<<" "<<r<<endl;
                    cin>>ret;
                    if(ret)
                        l=mid;
                    else
                        r=mid-1;
                }
                else{
                    cout<<"2 "<<l<<" "<<mid<<endl;
                    cin>>ret;
                    if(ret)
                        r=mid;
                    else
                        l=mid+1;
                }
            }
            R=l;
        }
        else{
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                int ret;
                cout<<"2 1 "<<mid<<endl;
                cin>>ret;
                if(ret==mid-2)
                    r=mid;
                else
                    l=mid+1;
            }
            R=l;
            l=1,r=n;
            while(l<r){
                int mid=(l+r)>>1;
                if((l+r)&1)
                    mid++;
                int len=mid-l+1;
                int ret;
                cout<<"2 "<<mid<<" "<<n<<endl;
                cin>>ret;
                if(ret==n-mid-1)
                    l=mid;
                else
                    r=mid-1;
            }
            L=l;
        }
        cout<<"3 "<<L<<" "<<R<<endl;
    }
    return 0;
}
```

[100 pts](https://www.luogu.com.cn/record/243320537)

:::

在 C1 后的两个小时，终于 AC 了 C2。（阿岁神力）

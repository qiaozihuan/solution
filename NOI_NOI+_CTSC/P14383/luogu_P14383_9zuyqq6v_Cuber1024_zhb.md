## P14383 [JOISC 2017] 港口设施 / Port Facility

观察样例，不难发现答案是 $0$ 或者 $2$ 的整数幂次。

转换一下题意，题目要求最后分出来的两组集装箱，其任意两个的到达时间的区间只能是包含关系或者是不相交关系，不能是相交。

很容易想到一个比较简单的做法，按照左端点大小升序排序，每一个集装箱和与这一其相交的所有集装箱都不能在同一组，用扩展域并查集维护相互之间的关系。

但是这样子是 $O(n^2)$ 的，考虑优化。

考虑到并查集其实是有传递性的，因此对于每一个集装箱，维护与其相交的所有集装箱的关系，等价于只维护这个集装箱与这一段内某一个集装箱的关系。同时，与同一个集装箱相交的那些集装箱，应当要在同一个组里。这一点可以用小根堆和链表维护。

时间复杂度约位 $O(n \log n)$。

细节比较多，难点在实现上。

::::success[AC CODE]

```cpp
#include<iostream>
#include<queue>
#include<algorithm>
using namespace std;
const int N = 1e6+5;
using ll = long long;
const ll mod = 1e9+7;
pair<int, int> a[N];
int fa[N << 1];
int getfa(int x)
{
    int r = x, i;
    while(fa[r] != r)
        r = fa[r];
    while(fa[x] != r)
        i = fa[x], fa[x] = r, x = i;
    return r;
}
priority_queue<pair<int,int>, vector<pair<int,int> >, greater<pair<int,int> > > q;
int nxt[N];
ll fpow(ll x, ll y)
{
    ll res = 1;
    while(y)
    {
        if(y & 1)
            res = res * x % mod;
        x = x * x % mod;
        y >>= 1;
    }
    return res;
}
int main()
{
    int n, i, lst, head, temp, ans=0;
    cin >> n;
    for(i = 1; i <= n; i++)
        cin >> a[i].first >> a[i].second;
    sort(a+1, a+1+n);
    for_each(fa+1, fa+1+n+n, [](int &x){        // 并查集初始化 
        x = &x - fa;
    });
    for(i = 1; i <= n ;i++)
    {
        while(!q.empty() && q.top().first < a[i].first)      // 去掉与当前这个点没有交集的点  
        {
            temp = q.top().second;
            q.pop();
            if(nxt[temp])
                q.push(make_pair(a[nxt[temp]].second, nxt[temp]));
        }
        head = lst = -1;
        while(!q.empty() && q.top().first < a[i].second)      // 维护有交集的点 
        {
            temp = q.top().second;
            q.pop();
            if(getfa(i) == getfa(temp))                       // 出现矛盾，无解 
                return cout << 0, 0;
            fa[getfa(i+n)] = getfa(temp);                     // 这两个不能在同一组内 
            fa[getfa(temp+n)] = getfa(i);
            if(lst != -1)
            {
                nxt[lst] = temp;                              // 将这些点连到一个链表上 
            }
            else
                head = temp;   // 要保持 head 维护的是最小的点，以方便入队 
            lst = temp;
        }
        if(head != -1)
            q.push(make_pair(a[head].second, head));
        q.push(make_pair(a[i].second, i));
    }
    for(i = 1; i <= n + n; i++)
        if(fa[i] == i)
            ans++;
    cout << fpow(2, ans / 2);      // 因为是扩展域，所以要除以2  
    return 0;
}
```
::::

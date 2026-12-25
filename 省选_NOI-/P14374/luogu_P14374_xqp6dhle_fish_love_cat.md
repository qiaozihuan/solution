从[经验](https://www.luogu.com.cn/discuss/257485)来的。

反贪题单里的题。

---

考虑反悔贪心。

我们把所有点插进堆里面，取最大的拿出来吃掉。

但是有可能这个最大的过一会不优了，我们需要把这个踢出去。

因为要多拿一个点，所以踢了这个点以后两边肯定都要选上。

于是你把前后两个的和减去当前这个数插进堆里，把前后两个数删掉，相当于合并出了一个新的点。

如果拿了新的点那么原先的这个数就会被踢出去，这就做到了反悔。

于是就成了一个子问题状物，一直处理下去即可。

需要使用链表来维护上下家。

注意边界问题。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int a[300005];
struct delete_Q{
    priority_queue<pair<int,int>>q1,q2;
    void push(pair<int,int>x){
        q1.push(x);
    }
    void pop(pair<int,int>x){
        q2.push(x);
    }
    bool empty(){
        while(!q2.empty()&&q1.top()==q2.top())
            q1.pop(),q2.pop();
        return q1.empty();
    }
    pair<int,int>top(){
    	if(empty())exit(75);// 返回 RE code 75 则说明判空判炸了
        return q1.top();
    }
}q;
int pre[300005],nxt[300005];
signed main(){
    int n,m;
    cin>>n;
    m=n/2+(n&1);
    for(int i=1;i<=n;i++)
    cin>>a[i];
    a[0]=-1e18;
    a[n+1]=-1e18;
    for(int i=1;i<=n;i++)
    q.push({a[i],i}),pre[i]=i-1,nxt[i]=i+1;
    int sum=0;
    while(m--){
        sum+=q.top().first;
        int x=q.top().second;
        q.pop(q.top());
        int flc=a[pre[x]]+a[nxt[x]]-a[x];
        a[x]=flc;
        q.push({flc,x});
        if(pre[x]!=0)
        q.pop({a[pre[x]],pre[x]}),
        nxt[pre[pre[x]]]=x,
        pre[x]=pre[pre[x]];
        if(nxt[x]!=n+1)
        q.pop({a[nxt[x]],nxt[x]}),
        pre[nxt[nxt[x]]]=x,
        nxt[x]=nxt[nxt[x]];
        cout<<sum<<'\n';
    }
    return 0;
}
// 一直以来只露出忧愁表情的她，不知不觉间开始以温暖、柔和的表情浮现幸福的笑容
// ——在我眼中看似如此。

// 这也许是我的自以为是，又或者是自我感觉良好。
// 但是我觉得，事情逐渐开始朝向好的方向发展。

// ——这样下去，我也许能以自己的方法达成委托。
```

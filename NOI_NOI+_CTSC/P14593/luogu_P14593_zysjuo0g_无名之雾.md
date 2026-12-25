来一个不需要注意力的反悔贪心。

## solution

考虑序列中一对二元组 $(a_1,b_1),(a_2,b_2)$ 如果邻项交换不优，当且仅当我们可以在做完第一个二元组之后做第二个二元组而不能在做完第二个二元组之后做第一个二元组。

形式化来讲就是 $a_1<b_2$ 且 $a_2>b_1$ 不妨考虑直接将这两个式子加起来，于是便有：$a_1+b_1<a_2+b_2$。我们不妨直接按照这个策略排序。然后按照这个顺序进行调整。

开一个优先队列，在能做这个二元组的时候就做。并把 $b_i$ 压到队列里。如果不能做了，就考虑和堆顶比较谁更优，如果更优的话替换掉即可。

:::success[code]

```cpp
#include<bits/stdc++.h>
using namespace std;
#define int long long
inline int read(){
    int s=0,w=1;
    char ch=getchar();
    while(ch<'0'||ch>'9'){if(ch=='-')w=-1;ch=getchar();}
    while(ch>='0'&&ch<='9')s=s*10+ch-'0',ch=getchar();
    return s*w;
}
inline void out(int x){
    if(x==0){putchar('0');return;}
    int len=0,k1=x,c[10005];
    if(k1<0)k1=-k1,putchar('-');
    while(k1)c[len++]=k1%10+'0',k1/=10;
    while(len--)putchar(c[len]);
}
const int N=1e6+5;
pair<int,int>a[N];
signed main(){
    // freopen("x.in","r",stdin);
    // freopen("x.out","w",stdout);
    int n=read();
    for(int i=1;i<=n;i++)a[i]={read(),read()};
    sort(a+1,a+n+1,[](pair<int,int>x,pair<int,int>y){
        if(x.first+x.second==y.first+y.second)return x.second<y.second;
        return x.first+x.second<y.first+y.second;
    });priority_queue<int>q;int ans=0;
    // for(int i=1;i<=n;i++)cout<<a[i].first<<" "<<a[i].second<<"\n";
    for(int i=1;i<=n;i++){
        // if(q.empty())cout<<i<<" "<<-1<<"\n";
        // else cout<<i<<" "<<q.top()<<"\n";
        if(q.empty()){ans++;q.emplace(a[i].second);continue;}int u=q.top();
        if(u<=a[i].first){ans++;q.emplace(a[i].second);continue;}q.pop();
        if(u<a[i].second){q.emplace(u);continue;}
        if(q.empty()){q.emplace(a[i].second);continue;}
        if(q.top()<=a[i].first){q.emplace(a[i].second);continue;}q.emplace(u);
    }cout<<ans;
    return 0;
}
```

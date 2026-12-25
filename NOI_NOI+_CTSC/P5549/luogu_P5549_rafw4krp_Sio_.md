感觉有的题解是在瞎扯了。    
首先一定有个点在圆上，不然很明显可以缩小。    
枚举这个点，二分半径，看其他的每个点在哪段夹角的区间内能被取到，前缀和一下就行了。    

这个是两个 log 的。接下来是一个比较离谱的优化。    
考虑我们在二分当前点 $p$ 的最小半径之前，如果 $\textrm{check}(p,ans)$ 的值为 0，$ans$ 是当前的枚举过的点的最小半径。那么以这个点在圆上的最小半径一定不是答案，那么我们就可以直接不二分这个点。

二分的点的个数和每个点的最小半径的单调栈长度有关。根据经典结论，随机的一个数列的单调栈的期望长度是 $\log{n}$ 级别的。    
于是我们随机枚举点的顺序，时间复杂度就是 $O(n^2\log{n}+n\log^2{n}\log{\frac{V}{\epsilon}})$ 的。

```cpp
#include<bits/stdc++.h>
using namespace std;
const int maxn=4005;
struct node{int x,y;}p[maxn];
int n,m,sum[maxn];
double ans=1e9,eps=1e-8,pi=M_PI;
bool check(int k,double len)
{
    int tot=0;
    map<double,int> mp;
    double x=p[k].x,y=p[k].y;
    vector<pair<double,double>> v;
    vector<double> s;
    for(int i=1;i<=n;i++)
    {
        sum[i]=sum[i+n]=0;
        if(i==k) continue;
        double X=p[i].x-x,Y=p[i].y-y;
        double d=atan2(Y,X),dis=sqrt(X*X+Y*Y)/2.0;
        if(dis>len) continue;
        double h=sqrt(len*len-dis*dis);
        double D=atan2(h,dis),l=d-D,r=d+D;
        if(l<=-pi) l+=2*pi;
        if(r>pi) r-=2*pi;
        v.push_back({l,r});
        s.push_back(l),s.push_back(r);
    }
    if(s.size()+1<m) return 0;
    sort(s.begin(),s.end());
    mp[s[0]]=++tot;
    for(int i=1;i<s.size();i++) if(s[i]!=s[i-1]) mp[s[i]]=++tot;
    for(int i=0;i<v.size();i++)
    {
        int l=mp[v[i].first],r=mp[v[i].second];
        if(l<=r){sum[l]++,sum[r+1]--;continue;}
        sum[l]++,sum[1]++,sum[r+1]--;
    }
    for(int i=1;i<=tot;i++)
    {
        sum[i]+=sum[i-1];
        if(sum[i]+1>=m) return 1;
    }
    return 0;
}
int main()
{
    vector<int> v;
    cin>>n>>m;
    for(int i=1;i<=n;i++) cin>>p[i].x>>p[i].y,v.push_back(i);
    random_shuffle(v.begin(),v.end());
    for(auto x:v)
    {
        if(check(x,ans-eps)==0) continue;
        double l=0,r=1e5;
        while(l+eps<r)
        {
            double mid=(l+r)/2;
            if(check(x,mid)==1) r=mid;
            else l=mid;
        }
        ans=l;
    }
    cout<<fixed<<setprecision(8)<<ans<<"\n";
}
```

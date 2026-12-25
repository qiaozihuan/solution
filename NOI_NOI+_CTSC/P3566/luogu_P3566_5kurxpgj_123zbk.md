**题意简述**：

有 $k$ 种砖块，给定第一和最后一个砖块的颜色，问是否有一种排法满足相邻砖块颜色不同。

**主体思路**：

贪心的思路显然。为了保证相邻砖块颜色不同，一定是先放颜色数量最多的砖块，如果和上一个颜色相同就将颜色第二多的砖块拿出来。同时，为了避免和最后一个块颜色相同，在有多种砖块颜色相同时，优先放和最后一个块颜色相同的砖块。

最后，如果放块的中途只剩下一种颜色或者倒数第二块和最后一个块颜色相同则无解，反之则有解。

用优先队列维护即可，注意特判一些情况。

**code**:

```cpp
#include <bits/stdc++.h>
using namespace std;
const int N=1e6+5;
int n,s,t,lst,sum,a[N],ans[N];
struct node
{
    int w,id;
    bool operator <(const node &ret) const{
        if(w==ret.w){
            return id!=t;
        }
        return w<ret.w;
    }
};
priority_queue <node> q;
int main()
{
    //freopen("data.in","r",stdin);
    cin>>n>>s>>t;
    for(int i=1;i<=n;i++){
        scanf("%d",&a[i]);
    }
    if(s==t and a[s]==1){
        printf("%d\n",(n==1)?s:0);
        exit(0);
    }
    for(int i=1;i<=n;i++){
        sum+=a[i];
        a[i]-=((i==s)+(i==t));
        if(a[i]<0) return printf("0"),0;
        if(a[i]){
            q.push({a[i],i});
        }
    }
    ans[1]=s,ans[sum]=t,lst=s;
    for(int i=2;i<sum;i++){
        node u=q.top();
        int w=u.w,id=u.id;
        q.pop();
        if(id==lst){
            if(q.empty()){
                printf("0");
                exit(0);
            }
            else{
                node v=q.top();
                int w2=v.w,id2=v.id;
                q.pop();
                ans[i]=id2;
                w2--;
                if(w2){
                    q.push({w2,id2});
                }
                q.push({w,id});
                lst=id2;
            }
        }
        else{
            ans[i]=id;
            w--;
            if(w){
                q.push({w,id});
            }
            lst=id;
        }
    }
    if(ans[sum-1]==ans[sum]) printf("0");
    else{
        for(int i=1;i<=sum;i++){
            printf("%d",ans[i]);
            if(i!=sum) printf(" ");
        }
    }
    return 0;
}
```

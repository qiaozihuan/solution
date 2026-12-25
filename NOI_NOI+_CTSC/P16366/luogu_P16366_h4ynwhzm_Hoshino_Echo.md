模拟赛 20min 场了，哪有紫啊。

考虑直接维护这个题，你考虑利用贪心的方式类似合并，如果一个位置 $b$ 小于 $0$ 直接并到前面大于 $0$ 的，如果前面没有取最小是不劣的。对于最后大于 $0$ 的位置能取到哪就取到哪，用类似的方式去做维护一下就没了啊。

```cpp
#include <bits/stdc++.h>
using namespace std;

const int N=1e6+5;
long long a[N],b[N],sa[N];
int p[N];
int w[N],s[N],cnt,top;
pair<long long,int>st[N];
int main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    int n;
    cin>>n;
    for(int i=1;i<=n;i++) cin>>a[i]>>b[i];
    for(int i=1;i<=n;i++) sa[i]=sa[i-1]+a[i];
    for(int i=1;i<=n;i++) cin>>p[i];
    for(int i=1;i<=n;i++) if(p[i]!=-1) w[++cnt]=i,s[cnt]=p[i];
    long long ans=0;
    for(int i=1;i<=cnt;i++){
        int l=s[i-1]+1,r=s[i];
        int tl=w[i-1],tr=w[i]-1;
        ans+=(sa[r]-sa[l-1]);
        top=0;
        for(int j=l;j<=r;j++){
            if(b[j]>=0) st[++top]={b[j],j};
            else{
                while(top&&st[top].first+b[j]<0){
                    b[j]+=st[top].first; 
                    top--;
                }
                if(top==0) ans+=b[j]*tl;
                else st[top].first+=b[j];
            }
        }
        for(int j=1;j<=top;j++) ans+=st[j].first*min(st[j].second-1,tr);
    }
    int lst=s[cnt]+1;
    if(lst>n){cout<<ans<<endl;return 0;}
    int tl=w[cnt],tr=n-1;
    long long fans=ans;top=0;
    for(int i=lst;i<=n;i++){
        if(b[i]>=0) st[++top]={b[i],i},ans+=1LL*min(tr,i-1)*b[i];
        else{
            while(top&&st[top].first+b[i]<0){
                b[i]+=st[top].first;
                ans-=st[top].first*min(tr,st[top].second-1);
                top--;
            }
            if(top==0) ans+=b[i]*tl;
            else{
                ans+=b[i]*min(st[top].second-1,tr); 
                st[top].first+=b[i];
            }
        }
        ans+=a[i];
        fans=max(fans,ans);
    }
    cout<<fans<<endl;
    return 0;
}
```

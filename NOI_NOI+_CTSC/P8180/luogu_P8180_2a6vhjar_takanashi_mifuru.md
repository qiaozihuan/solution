考虑假设第 $i$ 个点左边第一个比他小的点为 $l_i$，则显然区间 $(l_i,i)$ 要么相交要么包含。

那么现在枚举到第 $i$ 个点，对于可选的 $l$ 中，如果他不选择其中最大的，则最大的必然会被后面的某个点选中，则这样的话就会有两个开区间产生交，不合法，所以他强制选择其中标号最大的。

$r$ 数组则是以此类推，我们这样就可以确定 $l$ 数组和 $r$ 数组的取值。

容易发现我们可以用这个东西建笛卡尔树，那么每次决策的分歧就在笛卡尔树的分叉，我们可以用组合数选择把一些数组开，然后就可以了，时间复杂度 $O(n\log n)$ 精细实现可以丢掉 $\log$ 不过我比较懒就直接写了。

```cpp
#include<bits/extc++.h>
#define int long long
using namespace std;
int n;
int L[1000005],R[1000005];
struct node{
    int lt,rt;
}A[1000005];
map<int,int> mp[1000005];
int ans=1;
const int P=998244353;
int power(int x,int y=P-2){
    if(y==0)return 1;
    int tmp=power(x,y>>1);
    if(y&1)return tmp*tmp%P*x%P;
    return tmp*tmp%P;
}
int fac[1000005];
int invfac[1000005];
int C(int n,int m){
    return fac[n]*invfac[m]%P*invfac[n-m]%P;
}
void getans(int lt,int rt){
    if(lt>=rt)return;
    int mid=mp[lt][rt];
    // printf("%lld %lld %lld\n",lt,rt,mid);
    ans=ans*C(rt-lt,mid-lt)%P;
    getans(lt,mid-1);
    getans(mid+1,rt);
    return;
}
signed main(){
    scanf("%lld",&n);
    fac[0]=1;
    for(int i=1;i<=n;i++)fac[i]=fac[i-1]*i%P;
    invfac[n]=power(fac[n]);
    for(int i=n;i>=1;i--)invfac[i-1]=invfac[i]*i%P;
    for(int i=1;i<=n;i++){
        scanf("%lld",&L[i]);
    }
    for(int i=1;i<=n;i++){
        scanf("%lld",&R[i]);
    }
    sort(L+1,L+1+n);
    int j=1;
    priority_queue<int> q;
    for(int i=1;i<=n;i++){
        while(j<=n&&L[j]<i){
            q.push(L[j]);
            j++;
        }
        A[i].lt=q.top()+1;
        q.pop();
    }
    sort(R+1,R+1+n);
    j=n;
    for(int i=n;i>=1;i--){
        while(j>=1&&R[j]>i){
            q.push(-R[j]);
            j--;
        }
        A[i].rt=-q.top()-1;
        q.pop();
    }
    for(int i=1;i<=n;i++){
        mp[A[i].lt][A[i].rt]=i;
    }
    getans(1,n);
    printf("%lld\n",ans);
    return 0;
}
```

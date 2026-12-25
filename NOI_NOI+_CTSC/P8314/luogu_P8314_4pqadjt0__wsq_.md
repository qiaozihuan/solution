题目中提到最大值最小，考虑二分答案并判断可行性。  

我们可以发现，如果将一个下面的公园移动到上面后，下面的所有社区都仍然能在被我们二分出来的 $mid$ 距离内覆盖，则移动到上面显然对上面更优，既对全局更优。我们可以记录最深的未被覆盖的社区和最浅的公园，然后就能求出在某一个社区是否需要新建公园。

具体流程：  
1. 先访问每一个子节点，并更新最浅的公园以及其子树内公园数量。
2. 求出最浅的公园后，遍历每一个子节点，若对应的最深的未被覆盖的社区不能被最浅的公园覆盖，则更新最深的未被覆盖的社区。
3. 如果最深的未被覆盖的社区超过了 $mid$，或当前节点为根且仍存在未被覆盖的社区，则需要将当前节点设为公园。

坑点：  
* 若当前节点也未能被最浅的公园覆盖，则最深的未被覆盖的社区的初始值不应为 $-\infin$ 而应为 $0$（要考虑到当前节点）。
* 若最终求出来公园数量未达到 $k$，则还需要随便将没有公园的社区输出直到公园数量达到 $k$。
* 十年 OI 一场空，不开 `long long` 见祖宗。
* 多测不清空，亲人两行泪，在本题里还额外包括最后求 $l$ 对应答案时。

附上包含更多细节的代码：  
```cpp
#include <iostream>
#include <cstdio>
#include <algorithm>
#include <cstring>
using namespace std;
#define maxn 200005
typedef long long ll;
struct edge{
	ll to,next,len;
}e[maxn*2];
ll n,k,h[maxn],tot,l,r=200000000000005,mid,dp1[maxn],dp2[maxn],num[maxn];
bool is[maxn];
void addedge(ll u,ll v,ll w){
	e[++tot].to=v;
	e[tot].next=h[u];
	e[tot].len=w;
	h[u]=tot;
	return;
}
void dfs(ll x,ll fa,ll l){
    dp1[x]=200000000000005;
    dp2[x]=-200000000000005;//初始值
    for(ll i=h[x];i;i=e[i].next){
        if(e[i].to==fa){
            continue;
        }
        dfs(e[i].to,x,e[i].len);
        dp1[x]=min(dp1[x],dp1[e[i].to]+e[i].len);
        num[x]+=num[e[i].to];
    }
    if(dp1[x]>mid){
        dp2[x]=0;
    }//若当前节点也未能被最浅的公园覆盖，则最深的未被覆盖的社区的要考虑到当前节点
    for(ll i=h[x];i;i=e[i].next){
        if(e[i].to==fa){
            continue;
        }
        if(dp1[x]+dp2[e[i].to]+e[i].len>mid){//这一句是防止最浅的公园把其他子树的最深的未被覆盖的社区覆盖了
            dp2[x]=max(dp2[x],dp2[e[i].to]+e[i].len);
        }
    }
    if((dp2[x]+l>mid)||(x==1&&dp2[x]>=0)){//该节点需要建公园
        is[x]=true;
        num[x]++;
        dp1[x]=0;
        dp2[x]=-200000000000005;
    }
    return;
}
int main(){
    cin>>n>>k;
    for(ll i=1;i<n;i++){
        ll a,b,w;
        cin>>a>>b>>w;
        addedge(a,b,w);
        addedge(b,a,w);
    }
    while(l<r){
        memset(dp1,0,sizeof(dp1));
        memset(dp2,0,sizeof(dp2));
        memset(num,0,sizeof(num));
        memset(is,false,sizeof(is));
        mid=(l+r)/2;
        dfs(1,0,0);
        if(num[1]>k){
            l=mid+1;
        }
        else{
            r=mid;
        }
    }
    cout<<l<<endl;
    mid=l;
    memset(dp1,0,sizeof(dp1));
    memset(dp2,0,sizeof(dp2));
    memset(num,0,sizeof(num));
    memset(is,false,sizeof(is));//一定要清空！！！
    dfs(1,0,0);
    for(int i=1;i<=n;i++){
        if(is[i]){
            cout<<i<<' ';
            k--;
        }
    }
    for(int i=1;i<=n;i++){//补全至 k
        if(!k){//这句话一定要有
            break;
        }
        if(!is[i]){
            cout<<i<<' ';
            k--;
        }
    }
    return 0;
}
```

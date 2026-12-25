直接求 $T$ 不太能做，考虑二分答案转化为可行性问题。

对于每位学生，不能与 $[T+1,n]$ 的同学选择同一位老师，且每位同学只能选择两位老师，发现与 2-SAT 结构契合。

考虑如何建图。两位不能选择同一位老师的同学之间，至少有一位都能选择的老师，如果其中一位同学选择了这位老师，则另一位同学只能选择他能选择的另一位老师。

具体地，若同学 $a$ 能选择老师 $0,1$，同学 $b$ 能选择老师 $1,2$。若同学 $a$ 选择了老师 $1$，则同学 $b$ 只能选择老师 $2$。

按照这种关系建图后，直接跑 2-SAT 验证可行性即可。

时间复杂度 $\mathcal O(n^2 \log n)$。

:::info[Code]
```cpp
#include <bits/stdc++.h>
using namespace std;
typedef long long ll;
const int N=2100;
int ain[N][N],num[N][2];
vector<int> a[N];
bool ins[N];
int dfn[N],low[N],b[N];
int tot=0,cnt=0;
stack<int> st;
void tarjan(int u){
    dfn[u]=low[u]=++tot;
    st.push(u);
    ins[u]=1;
    for (auto v : a[u]){
        if (!dfn[v]) tarjan(v),low[u]=min(low[u],low[v]);
        else if (ins[v]) low[u]=min(low[u],low[v]);
    }
    if (dfn[u]==low[u]){
        cnt++;
        while (st.size()){
            if (st.top()==u) break;
            b[st.top()]=cnt;
            ins[st.top()]=0;
            st.pop();
        }
        b[st.top()]=cnt;
        ins[st.top()]=0;
        st.pop();
    }
    return;
}
int n;
bool check(int t){
    for (int i=1;i<=n*2;i++){
        a[i].clear();
        ins[i]=dfn[i]=low[i]=b[i]=tot=cnt=0;
    }
    while (st.size()) st.pop();
    for (int i=1;i<=n;i++){
        for (int j=t+2;j<=n;j++){
            int x=ain[i][j];
            for (int k=0;k<=1;k++){
                for (int l=0;l<=1;l++){
                    if (num[i][k]==num[x][l]){
                        a[i+k*n].push_back(x+(1-l)*n);
                        a[x+l*n].push_back(i+(1-k)*n);
                    }
                }
            }
        }
    }
    for (int i=1;i<=n*2;i++){
        if (!dfn[i]) tarjan(i);
    }
    for (int i=1;i<=n;i++){
        if (b[i]==b[i+n]) return 0;
    }
    return 1;
}
int main(){
    scanf("%d",&n);
    for (int i=1;i<=n;i++){
        for (int j=1;j<=n;j++){
            scanf("%d",&ain[i][j]);
        }
        if (ain[i][1]==0) num[i][0]=1,num[i][1]=2;
        if (ain[i][1]==1) num[i][0]=0,num[i][1]=2;
        if (ain[i][1]==2) num[i][0]=0,num[i][1]=1;
    }
    int l=0,r=n-1,ans=-1;
    while (l<=r){
        int mid=(l+r)/2;
        if (check(mid)) r=mid-1,ans=mid;
        else l=mid+1;
    }
    printf("%d\n",ans);
    return 0;
}
```
:::

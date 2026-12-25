学完 CDQ 分治之后写发题解巩固一下。

---

把平面上的点按 $x$ 坐标升序排序，考虑对 $x=\text{mid}$ 左右分治，处理跨越 $x = \text{mid}$（下称分割线）的答案数。

将点对刻画为“分割线左点贡献给右点”。

左右点各自按 $y$ 升序排序。

不难发现若对于左点 $P_1(x_1,y_1)$，存在左点 $P_2(x_2,y_2)$ 将 $P_1$ 偏序，那么 $P_1$ 贡献的右点 $P_3(x_3,y_3)$ 一定满足 $y_3 \le y_2$。显然成立，不然 $P_2$ 就被框在 $P_1 - P_3$ 矩形里了。

用扫描线的思想发现我们实际上维护了一个左部点单调栈：随着 $y$ 的增大，单调栈 $x$ 逐渐减小。

---

写完你会发现样例都过不了，这是因为右部点也存在与左部类似的偏序关系。

所以我们找到偏序当前右部点 $Q_1(x_1,y_1)$ 的最近右部点 $Q_2(x_2,y_2)$，也就是**上一个处理的在 $Q_1$ 左边的右部点**。我们在单调栈上二分一下 $y_2$ 就行了。

时间复杂度 $\mathcal O(n \log^2 n)$。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;

const int N=200005,V=200000;
int n,ans,t[N],t2[N],lx[N],ly[N];
struct node{
    int x,y;
    bool operator<(const node&rhs)const{
        return x==rhs.x?y<rhs.y:x<rhs.x;
    }
}a[N],b[N];

int lowbit(int x){return x&-x;}
void add(int x,int v){for(;x<=V;x+=lowbit(x))t[x]+=v;}
int query(int x){if(x<0)return 0;int ret=0;for(;x;x-=lowbit(x))ret+=t[x];return ret;}
void upd(int x,int c){for(;x<=V;x+=lowbit(x))if(c)t2[x]=max(t2[x],c);else t2[x]=0;}
int find(int x){int ret=0;for(;x;x-=lowbit(x))ret=max(ret,t2[x]);return ret;}

void solve(int l,int r){
    if(l==r)return;
    int mid=l+r>>1;
    solve(l,mid);
    solve(mid+1,r);
    vector<int>stk;
    int p1=l,p2=mid+1,p3=l;
    while(p3<=r){
        if(p2>r||(p1<=mid&&a[p1].y<=a[p2].y)){
            while(!stk.empty()&&a[p1].x>a[stk.back()].x){
                add(a[stk.back()].y,-1);
                stk.pop_back();
            }
            add(a[p1].y,1);
            stk.push_back(p1);
            b[p3++]=a[p1++];
        }else{
            int y=find(a[p2].x);
            ans+=stk.size()-query(y-1);
            upd(a[p2].x,a[p2].y);
            b[p3++]=a[p2++];
        }
    }
    while(!stk.empty()){
        add(a[stk.back()].y,-1);
        stk.pop_back();
    }
    for(int i=mid+1;i<=r;i++)upd(a[i].x,0);
    for(int i=l;i<=r;i++)a[i]=b[i];
}

signed main(){
    ios::sync_with_stdio(false);
    cin.tie(0);cout.tie(0);
    cin>>n;
    for(int i=1;i<=n;i++){
        cin>>a[i].x>>a[i].y;
        lx[i]=a[i].x,ly[i]=a[i].y;
    }
    sort(lx+1,lx+n+1);
    sort(ly+1,ly+n+1);
    for(int i=1;i<=n;i++){
        a[i].x=lower_bound(lx+1,lx+n+1,a[i].x)-lx;
        a[i].y=lower_bound(ly+1,ly+n+1,a[i].y)-ly;
    }
    sort(a+1,a+n+1);
    solve(1,n);
    cout<<ans;
}
```

[题目传送门](https://www.luogu.com.cn/problem/P5873)

居然没有 cdq 套 cdq 的题解，那么我来水一发。

### 题目分析

题面很简单，很模板的三维数点题，就是按时间数点前面有多少包含它的矩形，和矩形前面有多少它包含的点，数好后作为答案的贡献最终累加输出就行了。

### 方法

对于数矩形里有多少个点的问题的做法十分普遍，就把一个矩形拆成 $4$ 个点两正两负的数就行了。

对于数点被多少个矩形包含，因为每个矩形拆成了 $4$ 个点，那么考虑这个点在哪些位置会被一个矩形拆出的 $4$ 个点中的哪些点数到，自己画个图或者脑子里想一想，就能发现：
1. 如果被一个矩形包含，那么它只会被这个矩形拆出的右上角的那个点数到。
2. 如果没有被一个矩形包含，那么它要么会被这个矩形拆出的一正一负的点或总的 $4$ 个点数到，这种情况按照点的正负累加就刚好抵消掉；要么就不会被这个矩形拆出的点数到。

所以直接根据已经拆好的矩形的点的正负来累加贡献就行了。

时间复杂度为 $O(n\log^2n)$。

### 代码

```cpp
#include<bits/stdc++.h>
using namespace std;
struct node{
    int x,y,t,type,fh;//每个点
};
vector<node> tmp;
void cdq2(int l,int r,vector<node> &a,vector<int> &ans){
    if(l==r) return;
    int mid=l+r>>1;
    cdq2(l,mid,a,ans);cdq2(mid+1,r,a,ans);
    //数矩形前面有多少个点被它包含
    for(int i=l,j=mid+1,pcnt=0;j<=r;j++){
        if(a[j].type==2){
            while(i<=mid&&a[i].t<=a[j].t){
                if(a[i].type==1){
                    pcnt++;
                }
                i++;
            }
            ans[a[j].t]+=a[j].fh*pcnt;
        }
    }
    //数点前面有多少个矩形把它包含
    for(int i=l,j=mid+1,qcnt=0;i<=mid;i++){
        if(a[i].type==1){
            while(j<=r&&a[i].t>=a[j].t){
                if(a[j].type==2){
                    qcnt+=a[j].fh;
                }
                j++;
            }
            ans[a[i].t]+=qcnt;
        }
    }
    //归并排序
    int p=l,q=mid+1,idx=l;
    while(p<=mid&&q<=r){
        if(a[p].t<=a[q].t) tmp[idx++]=a[p++];
        else tmp[idx++]=a[q++];
    }
    while(p<=mid)
        tmp[idx++]=a[p++];
    while(q<=r)
        tmp[idx++]=a[q++];
    for(int i=l;i<=r;i++)
        a[i]=tmp[i];
}
vector<node> eq;
void cdq1(int l,int r,vector<node> &a,vector<int> &ans){
    if(l==r) return;
    int mid=l+r>>1;
    cdq1(l,mid,a,ans);cdq1(mid+1,r,a,ans);
    //单独取出左半的点和右半的矩形的点归并好
    eq.clear();
    int p=l,q=mid+1;
    while(p<=mid&&q<=r){
        while(p<=mid&&a[p].type==2) p++;
        while(q<=r&&a[q].type==1) q++;
        if(p<=mid&&q<=r){
            if(a[p].y<=a[q].y) eq.emplace_back(a[p++]);
            else eq.emplace_back(a[q++]);
        }
    }
    while(p<=mid){
        while(p<=mid&&a[p].type==2) p++;
        if(p<=mid)
            eq.emplace_back(a[p++]);
    }
    while(q<=r){
        while(q<=r&&a[q].type==1) q++;
        if(q<=r)
            eq.emplace_back(a[q++]);
    }
    //进入下一层cdq
    if(!eq.empty())
        cdq2(0,eq.size()-1,eq,ans);
    //归并排序
    p=l,q=mid+1;
    int idx=l;
    while(p<=mid&&q<=r){
        if(a[p].y<=a[q].y) tmp[idx++]=a[p++];
        else tmp[idx++]=a[q++];
    }
    while(p<=mid)
        tmp[idx++]=a[p++];
    while(q<=r)
        tmp[idx++]=a[q++];
    for(int i=l;i<=r;i++)
        a[i]=tmp[i];
}
signed main(){
    ios::sync_with_stdio(0);
    cin.tie(0),cout.tie(0);
    int q=rd();
    vector<node> a;
    vector<int> ans(q+1,0);
    for(int i=1;i<=q;i++){
        int type=rd();
        if(type==1){//点
            int x=rd(),y=rd();
            a.emplace_back(x,y,i,type,0);
        }
        else{//矩形
            int x1=rd(),y1=rd(),x2=rd(),y2=rd();
            a.emplace_back(x2,y2,i,type,1);
            a.emplace_back(x1-1,y1-1,i,type,1);
            a.emplace_back(x2,y1-1,i,type,-1);
            a.emplace_back(x1-1,y2,i,type,-1);
        }
    }
    tmp.resize(a.size());
    //按第一维排序
    sort(a.begin(),a.end(),[&](const node &u,const node &v){
        return u.x==v.x?u.type<v.type:u.x<v.x;
    });
    cdq1(0,a.size()-1,a,ans);//cdq
    long long res=0;//答案可能爆int
    for(int i=1;i<=q;i++){
        res+=ans[i];//累积贡献
        cout<<res<<'\n';//输出答案
    }
    return 0;
}
```

想出来一半然后不会了 /kel

---

手玩发现不用操作三可以做到令每一行间要么完全不同，要么完全相同。

注意到 $k\le n$，所以合法局面一定可以转化为两种情况：

 1. 当 $k\le n$，存在一行没有亮着的灯。

 2. 当 $k=n$，除上面一种情况外，还可能每行都有一个亮着的灯。

局面 1 是好做的，我们只需要枚举每一行钦定其无灯，然后取使其合法的最小代价即可。

然后我不会做局面 2 了 /qd

但是想到这里你可以先去把 [P10554](https://www.luogu.com.cn/problem/P10554) 过了，那题保证 $k<n$。

```cpp
#include<bits/stdc++.h>
using namespace std;
bitset<1005>a[1005];
int ans=1e9;
int main(){
    int n,k;
    cin>>n>>k;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=n;j++){
        char c;
        cin>>c;
        // a[i][j]=c=='o';
        a[i][j]=c=='1';
    }
    for(int i=1,sum=0;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(i==j)continue;
            bitset<1005>flc(a[i]^a[j]);
            sum+=min(n-(int)flc.count(),(int)flc.count());
        }
        ans=min(ans,sum),sum=0;
        //下面输出方案
        if(ans<=k){
            vector<pair<int,int> >ans;
            for(int j=1;j<=n;j++){
                if(i==j)continue;
                bitset<1005>flc(a[i]^a[j]);
                if(n-(int)flc.count()<(int)flc.count()){
                    for(int g=1;g<=n;g++)
                    if(a[j][g]==a[i][g])ans.push_back(make_pair(j,g));
                    ans.push_back(make_pair(j,0));
                }else{
                    for(int g=1;g<=n;g++)
                    if(a[j][g]!=a[i][g])ans.push_back(make_pair(j,g));
                }
            }
            for(int j=1;j<=n;j++)
            if(a[i][j])
            ans.push_back(make_pair(0,j));
            cout<<ans.size()<<'\n';
            for(int i=0;i<ans.size();i++)
            cout<<ans[i].first<<' '<<ans[i].second<<'\n';
            return 0;
        }
    }
    // puts(ans<=k?"DA":"NE");
    puts("-1");
    return 0;
}
```

返回局面 2，我们可以钦定第一行的某一位亮着，然后对其操作 3 转变回局面 1，然后直接做就行了。

由于行的顺序无关，所以操作非第一行的相同位与直接对第一行做是等价的，于是不用考虑其他情况了。

```cpp
#include<bits/stdc++.h>
using namespace std;
bitset<1005>a[1005];
int ans=1e9;
int main(){
    int n,k;
    cin>>n>>k;
    for(int i=1;i<=n;i++)
    for(int j=1;j<=n;j++){
        char c;
        cin>>c;
        a[i][j]=c=='o';
    }
    for(int i=1,sum=0;i<=n;i++){
        for(int j=1;j<=n;j++){
            if(i==j)continue;
            bitset<1005>flc(a[i]^a[j]);
            sum+=min(n-(int)flc.count(),(int)flc.count());
        }
        ans=min(ans,sum),sum=0;
    }
    for(int i=1,sum=1;i<=n&&k==n;i++){
        bitset<1005>flc(a[1]);
        if(flc[i])flc[i]=0;
        else flc[i]=1;
        for(int j=2;j<=n;j++){
            bitset<1005>clf(flc^a[j]);
            sum+=min(n-(int)clf.count(),(int)clf.count());
        }
        ans=min(ans,sum),sum=1;
    }
    puts(ans<=k?"DA":"NE");
    return 0;
}
```

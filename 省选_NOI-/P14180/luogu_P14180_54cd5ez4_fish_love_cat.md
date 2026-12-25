构造能力退化，想了好久的冒泡状物，但是过分复杂实在写不出来，于是卡了一个世纪。

五点多才想到简单的正解，最后差点没写完。

喵的所以 $O(n\log n)$ 的题你放了 $O(n^2)$ 过？

这显得我很笨蛋诶，恼火。

---

先考虑啥时候无解。

显然两个序列元素及其数量不同以及长度不同时无解。

剩下只讨论 $n=m$ 且 $a$ 重排后可以得到 $b$ 的情况。

对于 $n\le2$ 不用想直接特判处理掉。

手玩 $n=3$ 的部分，发现其操作等价于左右平移。

于是大力特判即可。

关于剩下的部分，显然一定都满足 $n\ge 4$，我们发现可以通过左右平移使得任意相邻的两位，原先在前的移到最后一个，而在后的移到第一个。

此时把中间的部分 $[2,n-1]$ 全部拉走，那么就实现了交换。

于是显然可以冒泡排序，那么就一定有解。

哪怕我们并不知道如何构造，这种情况下输出一个 `0` 也能拿 24pts 就是了。

送分的部分就是这样了。

```cpp
//『由于您提过，希望能尽速得到〈深渊咒术师〉阁下的回应……』

// 明明是昨天夜里才拜托的，竟然已经把回信带来了吗！莫妮卡心中不禁深深感动，琳也自豪地继续道出：

//『所以我把〈深渊咒术师〉绑过来了。』

// 唔唉──？一道怪异叫声从莫妮卡的喉咙响起。
#include<bits/stdc++.h>
#define int long long
using namespace std;
int a[50005],b[50005],c[50005],d[50005];
void solve(){
    int n,m;
    cin>>n>>m;
    for(int i=1;i<=n;i++)
    cin>>a[i],c[i]=a[i];
    for(int i=1;i<=m;i++)
    cin>>b[i],d[i]=b[i];
    if(n!=m){
        puts("-1");
        return;
    }
    sort(c+1,c+1+n);
    sort(d+1,d+1+m);
    for(int i=1;i<=n;i++){
        if(c[i]!=d[i]){
            puts("-1");
            return;
        }
    }
    if(n==2){
        if(a[1]!=b[1]||a[2]!=b[2])puts("-1");
        else cout<<"0\n";
        return;
    }
    if(n==3){
        if(a[1]==b[1]&&a[2]==b[2]&&a[3]==b[3])puts("0");
        else if(a[2]==b[1]&&a[3]==b[2]&&a[1]==b[3])puts("1\n2 3 0");
        else if(a[3]==b[1]&&a[1]==b[2]&&a[2]==b[3])puts("1\n1 2 1");
        else puts("-1");
        return;
    }
    cout<<"0\n";
}
signed main(){
    int t,h;
    cin>>t>>h;
    while(t--)solve();
    return 0;
}
// 「难、难以置信……不但劈头就把人绑走，还用那种旋转好几圈的方式降落……那算什么，那算什么，根本莫名其妙。我还以为内脏要从鼻孔喷出来了……」
```

---

由于构造是一般性的，所以相同的数字我们看成不同并不会有问题，因为对应的序列也可以提出对应的问题。

于是可以直接离散化，然后根据 $a$ 中数字在 $b$ 内的下标建立映射，最后将问题转变成对于一个序列升序排序的问题。

此时对于新数列的操作等同于对原数列的操作，因此返回答案时可以不做转化。

那么就是如何用这个操作在 $n$ 次内排序的问题了。

前面的交换的形式很容易想到冒泡排序对吧，模拟这个做法就可以做到 $O(n^2)$。

实现的好的话写一车分讨是可以做到 $n$ 次询问的，于是能拿到 85pts，加上特判可以取得 88pts 的高分。

这个时候其实论性价比，比起优化这一坨去打 T4 暴力更有优势。

你说得对，但是，这个做法特喵的过了。

我想了一个世纪优化实现口胡的无比复杂结果你告诉我这个过了？

哈哈哈哈。中间忘了，出题人。

---

数据水了放过去的错解不做讨论。

冒泡好像确实有点困难了，有没有什么更高妙的做法？

捡草稿纸的时候想出来了。

冒泡做法的本质是把点放到固定的位置上，那么我们为什么不直接把好的序列拿在手上，一块一块的把点拼上来呢？

具体的，我们先不惜一切代价的把某一个 $i$ 与 $i+1$ 或者 $i-1$ 放在一起，顺序按升序。

其实说是不惜一切代价，远距离放置代价是 $1$，相邻位交换代价也不过就是 $2$ 而已。

那么我们最坏就是用 $2$ 次操作完成了两个位置的粘合。

然后，这两个位置就可以一起拿出来移动了。

我们想要在后面添加一个 $i+2$，就把这一块放到 $i+2$ 的前面；我们想要在前面添加一个 $i-1$，就把这一块放到 $i-1$ 的后面。

以此类推，粘合以后就作为一个整体再到处放置拼接。

由于剩下只有 $n-2$ 个点需要拼，所以操作次数不会超过 $n$ 次。

接下来就是求解放在哪里的问题，容易发现核心关键在于动态维护点的下标。

因为问的是**未被选中**的点的下标，而一个数一旦粘合上整体之后就会一直被选，所以在下标的统计上类似于被删除了。

那么就是维护某一个点前面被删除的点数。

你想到了什么？

这就是树状数组最标准的形式啊。

所以用 BIT 维护一下就做完了。

我写的有点史，因为懒得选第一个点，主要是邻位交换的那一步不在边缘实在不直观，于是直接以第一位作为起始点了。

这样做的坏处是，如果 $a_1=n$ 的话，那么第一步粘合是下降，需要单独拿出来处理。

不过做法相近复制一下也就写完了。

```cpp
#include<bits/stdc++.h>
#define int long long
using namespace std;
int tree[50005];
int n,m;
int lowbit(int x){return x&(-x);}
int sum(int x,int sz[]){int ans=0; for(int i=x;i;i-=lowbit(i)) ans+=sz[i]; return ans;}
void add(int x,int y,int sz[]){for(int i=x;i<=n;i+=lowbit(i)) sz[i]+=y;}
struct fi_lsh{
    int id,x,lshx;
};
bool lsh1(fi_lsh x,fi_lsh y){
    return x.x<y.x;
}
bool lsh2(fi_lsh x,fi_lsh y){
    return x.id<y.id;
}
void lsh(int a[],int n){
    fi_lsh b[50005]={};
    for(int i=1;i<=n;i++)
        b[i].id=i,b[i].x=a[i];
    sort(b+1,b+1+n,lsh1);
    for(int i=1;i<=n;i++){
        b[i].lshx=i;
    }
    sort(b+1,b+1+n,lsh2);
    for(int i=1;i<=n;i++){
        a[i]=b[i].lshx;
    }
}
struct fish{
    int l,r,v;
};
#define caofeini chutiren
int a[50005],b[50005],c[50005],d[50005];
void solve(){
    cin>>n>>m;
    if(n==1&&m==1){
        int a,b;
        cin>>a>>b;
        if(a==b)cout<<0;
        else cout<<-1;
        cout<<endl;
        return;
    }
    for(int i=1;i<=n;i++)
    cin>>a[i],c[i]=a[i],tree[i]=0;
    for(int i=1;i<=m;i++)
    cin>>b[i],d[i]=b[i];
    if(n!=m){
        puts("-1");
        return;
    }
    sort(c+1,c+1+n);
    sort(d+1,d+1+m);
    for(int i=1;i<=n;i++){
        if(c[i]!=d[i]){
            puts("-1");
            return;
        }
    }
    if(n==2){
        if(a[1]!=b[1]||a[2]!=b[2])puts("-1");
        else cout<<"0\n";
        return;
    }
    if(n==3){
        if(a[1]==b[1]&&a[2]==b[2]&&a[3]==b[3])puts("0");
        else if(a[2]==b[1]&&a[3]==b[2]&&a[1]==b[3])puts("1\n2 3 0");
        else if(a[3]==b[1]&&a[1]==b[2]&&a[2]==b[3])puts("1\n1 2 1");
        else puts("-1");
        return;
    }
    lsh(a,n),lsh(b,m);
    map<int,int>mp;
    for(int i=1;i<=n;i++)
    mp[b[i]]=i;
    for(int i=1;i<=n;i++){
        int glc=a[i];
        a[i]=mp[a[i]];
    }
    for(int i=1;i<=n;i++)
        mp[a[i]]=i;
    vector<fish>ans;
    int xb=1,sz=1;
    add(xb,1,tree);
    if(a[1]==n){
        if(mp[a[1]-1]==2){
            ans.push_back({2,n,0});
            ans.push_back({2,n-1,2});
            xb=1,sz=2;
            add(2,1,tree);
        }else{
            ans.push_back({2,mp[a[1]-1],0});
            xb=mp[a[1]-1]-1,sz=2;
            add(mp[a[1]-1],1,tree);
        }
        for(int i=a[1]-2;i;i--){
            ans.push_back({xb,xb+sz-1,mp[i]-sum(mp[i],tree)});
            sz++,xb=mp[i]-sum(mp[i],tree);
            add(mp[i],1,tree);
        }
        cout<<ans.size()<<'\n';
        for(int i=0;i<ans.size();i++)
        cout<<ans[i].l<<' '<<ans[i].r<<' '<<ans[i].v<<'\n';
        return;
    }
    if(a[2]==a[1]+1)sz++,add(2,1,tree);
    else if(mp[a[1]+1]==3){
        ans.push_back({2,n,0});
        ans.push_back({2,n-1,2});
        xb=2,sz=2;
        add(3,1,tree);
    }else{
        ans.push_back({2,mp[a[1]+1]-1,0});
        xb=mp[a[1]+1]-1,sz=2;
        add(xb+1,1,tree);
    }
    for(int i=a[1]+2;i<=n;i++){
        ans.push_back({xb,xb+sz-1,mp[i]-sum(mp[i],tree)-1});
        xb=mp[i]-sum(mp[i],tree),sz++;
        add(mp[i],1,tree);
    }
    for(int i=a[1]-1;i;i--){
        ans.push_back({xb,xb+sz-1,mp[i]-sum(mp[i],tree)});
        sz++,xb=mp[i]-sum(mp[i],tree);
        add(mp[i],1,tree);
    }
    cout<<ans.size()<<'\n';
    for(int i=0;i<ans.size();i++)
    cout<<ans[i].l<<' '<<ans[i].r<<' '<<ans[i].v<<'\n';
}
signed main(){
    int t,h;
    cin>>t>>h;
    while(t--)solve();
    return 0;
}
//「等一等，不是，不是的。我知道把回收咒具的任务全扔在〈沉默魔女〉头上太说不过去，所以也用自己的方式思考过要怎么潜入校园……」

// 雷抽搐着喉咙，露出一脸阴森的微笑。

// 从他苍白的指缝间，可以看到粉红色的瞳孔正在闪烁不停。

//「结果，我就想到了……只要对赛莲蒂亚学园下咒，诅咒校园长满香菇就行了。如果校园里香菇丛生，就算是我也可以满怀自信，正大光明地走在里头……所以说，我这就努力诅咒赛莲蒂亚学园，请给我一点时间……」
```

---

> 很遗憾，您的《题解：P14180 「FAOI-R8」奶龙大战暴暴龙》不符合推荐标准。原因是：暴戾语言。

已郑重用遗忘的方式删除了暴戾语言。

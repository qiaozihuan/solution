为什么我赛时不会这个题？？？我连优秀的拆分都不会了 /ll

---

首先你发现这个形式很像优秀的拆分，于是复制一个串取反一下接在原串后面，然后接着尝试把优秀的拆分解法套上去做完了。

但是我猜不止我一个人忘了优秀的拆分是咋做的了。不能忘啊 /ll

枚举串长（A 的长度），然后定长分块，我们发现每个 AA 恰好包含两个分界点。

于是对每两个相邻的分界点正反各跑一遍 LCP，用 SA 维护即可，这样就能够简单计算得到这两个点产出的匹配次数。

那回到本题，你要求后半段的串是前面取反的结果，那你就把对第二个分界点的查询改到取反后的串上的对应点查询就可以了。

于是复杂度 $O(n\log n)$ 做完。我为什么不会这个题？？

---

```cpp
int n;
int rev(int x){
    return n-x+1;
}
int lcp(int x,int y){
    return slv.lcp(rev(x)+3*n,rev(y)+2*n);
}
int lcs(int x,int y){
    return slv.lcp(x+1,y+n+1);
}
signed main(){
    cin>>n;
    vector<int>ve;
    for(int i=1;i<=n;i++){
        int x;
        cin>>x;
        ve.push_back(x);
    }
    for(int i=0;i<n;i++)
    ve.push_back(-ve[i]);
    vector<int>ev=ve;
    reverse(ev.begin(),ev.end());
    ve.insert(ve.end(),ev.begin(),ev.end());
    slv.SA(ve);
    int ans=0;
    for(int siz=1;siz*2<=n;siz++)
    for(int i=siz;i+siz<=n;i+=siz){
        int f=min(lcp(i,i+siz),siz);
        int c=min({lcs(i,i+siz),siz-1,n-i-siz});
        ans+=max(0ll,f+c-siz+1);
    }
    cout<<ans;
    return 0;
}
//「......请问现在的时刻，以日本标准时间来说是几点？还有，今天是几月几日？」
//「七月二十日的晚上八点半......呢......」

//「......你没有看时钟就回答我......请问这个时间是正确的吗？」
//「我的房间根本没有时钟。我是个老师，我体内的生理时钟是以秒为单位的计算的。」

//「......」
//「这有什么好怀疑的吗？赛马的骑师甚至拥有以十分之一秒为单位的生理时钟呢，只要正常作息、正常运动，生理时钟是可以控制的。」
```

为啥 [t3](https://www.luogu.com.cn/article/jbcwlc3c) 被补完了但是没什么人补 t4 啊（

### 前言

退役人限时返场，听说蓝桥杯国赛也有难题，然后翻了下就翻到了这题。感觉除了代码不太好写也不算很难啊？

### 思路

容易把串分为 $10$ 类：单独的一个 `w`；或者按左右含 `owo` 的后缀和前缀分类。

除了一个串内部的贡献，其余的贡献均为合并是额外的贡献。这只包含
* 后缀 `o` + `w` + `o` 前缀
* 后缀 `ow` + `o` 前缀
* 后缀 `o` + `wo` 前缀

直观感受下会发现第一种不是很优（会同时占掉后面两类贡献的要素），所以先尽可能满足后两种。

事实上，只要不是所有相关的串都是前缀 `o` + `ow` 后缀，第二类贡献总可以取满；否则必须严格少于这样的串数（避免成环）。第三类同理。

为了同时取满后两类贡献，还需要保证不会出现后缀 `o` = `wo` 前缀且后缀 `ow` = `o` 前缀且所有权值均在两者之间的情况。

在考虑完后两类贡献后要再考虑 `w` 部分的贡献。如果前面两类都不会出现必须严格少于的情况且当前存在多余的前后缀 `o` 且 `w` 充足，那么这一步可能产生环。

可能产生环当且仅当所有含 `o` 前后缀的串都是以 `o` 开头 `o` 结尾的。于是这意味着前两类的贡献串合并后若含有前后缀 `o`，则必定两类连在一起且其首尾含 `o`。于是任一含非空前后缀串的都不能对应空前后缀。

于是直接计算就好了，总复杂度 $O(n)$。

### Code

以下是核心代码。

```cpp
uint Cnt[9],CL[3],CR[3];
int main()
{
    uint n,base=0;scanf("%u",&n);
    while(n--)
    {
        static chr C[1000005];scanf("%s",C);
        uint c=0;while(C[c])c++;
        if(c==1)
        {
            if(C[0]=='w')Cnt[0]++;else Cnt[4]++,CL[1]++,CR[1]++;
        }
        else
        {
            uint l=C[0]=='o'?1:(C[1]=='o'?2:0);
            uint r=C[c-1]=='o'?1:(C[c-2]=='o'?2:0);
            if(l||r)Cnt[l*3+r]++,CL[l]++,CR[r]++;
            for(uint j=2;j<c;j++)base+=C[j-2]=='o'&&C[j-1]=='w'&&C[j]=='o';
        }
        uint Lo=CL[1],Ro=CR[1],Lwo=CL[2],Row=CR[2],w=Cnt[0];
        uint ans=base;
        bol ok=false;
        if(Lo||Row)
        {
            if(Lo==Row&&Lo==Cnt[5])ans+=Lo-1,Lo=Row=1,ok=true;
            else if(Lo<=Row)ans+=Lo,Row-=Lo,Lo=0;
            else ans+=Row,Lo-=Row,Row=0;
        }
        if(Ro||Lwo)
        {
            if(Ro==Lwo&&Ro==Cnt[7])ans+=Ro-1,Lwo=Ro=1,ok=true;
            else if(Ro<=Lwo)ans+=Ro,Lwo-=Ro,Ro=0;
            else ans+=Lwo,Ro-=Lwo,Lwo=0;
        }
        if(!ok&&!Cnt[1]&&!Cnt[2]&&!Cnt[3]&&!Cnt[6]&&!Lo&&!Row&&!Ro&&!Lwo&&CL[1]&&CL[2])ans--,ok=true;
        if(ok||CL[0]||CR[0]||Lo!=Ro||!Lo||w<Lo)ans+=std::min({Lo,Ro,w});
        else ans+=std::min({Lo,Ro,w})-1;
        printf("%u\n",ans);
    }
    return 0;
}
```

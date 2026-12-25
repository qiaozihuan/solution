### 前言

这道题是为数不多**考验读题**的大模拟。如果题目没有完全理解就去写代码，你将会[浪费很多时间](https://www.luogu.com.cn/record/list?pid=P3693\&user=1057013)。

我猜你还没做这道题，快别做了，费肝。

## Part #1：冰雪弹幕

> 琪露诺站在第 $R$ 行 $C$ 列的位置，朝着方向 $D$ 发射了一个强度为 $S$ 的弹幕。
>
> $R,C,D,S\in\Z,0\le D\le7,0\le R,C,S<N$。
>
> 强度为 $S$ 的弹幕，可以使“处在发射方向直线上，距离琪露诺不超过 $S$ 格的所有格子（包括她站的格子）”的冷冻度都 $+1$。
>
> 格子的冷冻度最大为 $4$，弹幕不能穿过冰砖，弹幕超出雪地的部分忽略不计。

很明显，一次冰雪弹幕就是在地面向正四方或斜四方延申的直线，所以我们可以用坐标 $(x,y)$ 表示当前弹幕延申到了哪里。

如果 $(x,y)$ 处有方块，那么循环终止；否则，$(x,y)$ 处的冷冻度累加。记录一下经过的冷冻度 $\le 3$ 的格子，就是这次操作的答案。

注意：琪露诺所在的地方弹幕也会经过，只有地面能增加冷冻度。

```cpp line-numbers
void ice_barrage(int x,int y,int d,int s){
    int ans=0;
    s++; // 因为起点也算，所以要加一
    while(check(x,y)&&s){
        ans+=(!b[x][y][0]&&snow[x][y]<=3);
        snow[x][y]=min(snow[x][y]+1,4);
        x+=fx[d];
        y+=fy[d];
        s--;
    }
    cout<<"CIRNO FREEZED "<<ans<<" BLOCK(S)\n";
    return;
}
```

你拿到了 [$20$ 分](https://www.luogu.com.cn/record/292323399)。

## Part #2：收集冰砖

> 琪露诺走遍地图上所有冷冻度为 $4$ 的方格，每个方格可以收集一个冰砖，然后将它们的冷冻度归零。

很简单，把 $n\times n$ 的地图枚举一遍。

如果这个格子的冷冻度等于 $4$，就累加方块数，输出即可。

```cpp line-numbers
void make_block(){
    int cnt=0;
    for(int x=0;x<n;++x)
        for(int y=0;y<n;++y)
            if(!b[x][y][0]&&snow[x][y]==4){ // 这个地方没有冰砖，并且冷冻度等于 4
                cnt++;
                snow[x][y]=0; // 冷冻度归零
            }
    block+=cnt; // block 为剩余方块
    cout<<"CIRNO MADE "<<cnt<<" ICE BLOCK(S),NOW SHE HAS "<<block<<" ICE BLOCK(S)\n";
    return;
}
```

## Part #3：放置冰砖

> 在第 $R$ 行，第 $C$ 列，高度为 $H$ 的地方放置一个冰砖。
>
> $0\le R,C<N,0\le H<H_M$。
>
> 贴近地面的位置高度为 $0$。如果冰砖放置成功，那么琪露诺库存的冰砖数量将减 $1$。
>
> 如果放置的位置贴近地面，该位置冷冻度立即归 $0$。

> 1. 琪露诺目前没有任何冰砖，无法放置。这种情况下你需要输出：`CIRNO HAS NO ICE_BLOCK`。
> 2. 冰砖将放在半空中，无法依附其他任何冰砖，或者目标位置已有冰砖了。这种情况下你需要输出一行：`BAKA CIRNO,CAN'T PUT HERE`，并无视此次操作，不做任何工作。
> 3. 冰砖放在了规划建造房子的区域之外，即 $R<H_R$ 或 $R>H_R+H_x-1$ 或 $C<H_C$ 或 $C>H_C+H_Y-1$。请输出一行：`CIRNO MISSED THE PLACE`。尽管琪露诺放错了地方，**但你并不能阻止她放置这个冰砖**。
> 4. 冰砖留在了房子的内部，本应留空的地方被占用了，即 $H_R+1\le R\le H_R+H_X-2$ 且 $H_C+1\le C\le H_C+H_Y-2$ 在屋顶的高度固定下来前，我们将所有满足上式的情况都认为是放在了房屋内部。请输出一行：`CIRNO PUT AN ICE_BLOCK INSIDE THE HOUSE`。尽管琪露诺放错了地方，**但你并不能阻止她放置这个冰砖**。
> 5. 冰砖放在了正确的位置（不必考虑是否堵住了留给门的地方）请输出一行：`CIRNO SUCCESSFULLY PUT AN ICE_BLOCK,NOW SHE HAS x ICE_BLOCK(S)`。`x` 表示放过这块冰砖后琪露诺剩余的冰砖。

情况二：放置悬空的方块很容易判断，对于旁边的 $6$ 个方向（前后左右上下）检测有没有方块。如果都没有，方块即悬空。

情况三：套公式。不过方便起见，定义 $sx,sy$ 分别为冰屋 $x,y$ 坐标的最小值，$ex,ey$ 为最大值。如果冰砖的位置是 $(x_1,y_1)$ 那么只需要判断 $sx\le x_1\le ex,sy\le y_1\le ey$ 是否成立即可。

情况四：判断 $sx<x_1<ex,sy<y_1<ey$ 是否成立。

记得更新墙壁的最高高度，后面要用。

```cpp line-numbers
void put(int x,int y,int z){
    b[x][y][z]=1;
    if(!z) snow[x][y]=0;
    block--;
    return;
}
inline bool iswall(int x,int y){ // 后面要用
    return ((x==sx||x==ex)&&(y>=sy&&y<=ey))||((y==sy||y==ey)&&(x>=sx&&x<=ex));
}
void update_h(int z){
    blockh[z]--;
    if(z==roofh&&!blockh[z])
        while(roofh>0&&!blockh[roofh])
            roofh--;
    return;
}
void put_block(int x,int y,int z){
    if(!block){
        cout<<"CIRNO HAS NO ICE_BLOCK\n";
        return;
    }
    if(b[x][y][z]||(z>0&&!depend(x,y,z))){
        cout<<"BAKA CIRNO,CAN'T PUT HERE\n";
        return;
    }
    if(x<sx||x>ex||y<sy||y>ey){
        cout<<"CIRNO MISSED THE PLACE\n";
        put(x,y,z);
        return;
    }
    if(x>sx&&x<ex&&y>sy&&y<ey){
        cout<<"CIRNO PUT AN ICE_BLOCK INSIDE THE HOUSE\n";
        put(x,y,z);
        roofh=max(roofh,(z+1)*iswall(x,y)); // 更新墙壁最高高度，后面要用
        blockh[z+1]+=iswall(x,y); // 同上
        return;
    }
    put(x,y,z);
    roofh=max(roofh,(z+1)*iswall(x,y));
    blockh[z+1]+=iswall(x,y);
    cout<<"CIRNO SUCCESSFULLY PUT AN ICE_BLOCK,NOW SHE HAS "<<block<<" ICE_BLOCK(S)\n";
    return;
}
```

我们成功写完了 $15\%$ 的代码。

## Part #4 移除冰砖

> 取走第 $R$ 行，第 $C$ 列，高度为 $H$ 处的冰砖。

> 1. 目标位置没有冰砖，输出一行：`BAKA CIRNO,THERE IS NO ICE_BLOCK`
> 2. 目标位置有冰砖，并且在这个冰砖被移走后，至少有一个冰砖形成了一个悬空的块。
> 3. 琪露诺挪走了冰砖，并且其他冰砖不受任何影响。

需要动脑子写的是情况二。

考虑什么时候一个连通块悬空。

悬空？就是没碰到地面。如果方块在三维空间的坐标为 $(x,y,z)$，$z$ 为纵坐标，连通块悬空仅在没有方块 $z=0$ 时成立。

BFS 解决。

```cpp line-numbers
void remove(int x,int y,int z){ // 移除方块，增加剩余方块个数
    b[x][y][z]=0;
    if(iswall(x,y)) update_h(z+1);
    block++;
    return;
}
void drop(int x,int y,int z){ // 方块摔碎
    b[x][y][z]=0;
    if(iswall(x,y)) update_h(z+1);
    return;
}
inline bool chick(int x,int y,int z){ // 在冰屋的范围内
    return (x>=0&&x<n&&y>=0&&y<n&&z>=0&&z<maxh);
}
int connected_block(int x,int y,int z){ // 连通块，仅在连通块悬空时返回非零整数
    need_remove.clear();
    while(!q.empty()) q.pop();
    q.push({x,y,z});
    vis[x][y][z]=1;
    int cnt=0;
    int flag=1;
    while(!q.empty()){
        auto[x,y,z]=q.front();
        q.pop();
        cnt++;
        need_remove.push_back({x,y,z});
        if(!z) flag=0;
        for(int i=1;i<=6;++i){
            int tx=x+ffx[i];
            int ty=y+ffy[i];
            int tz=z+ffz[i];
            if(!chick(tx,ty,tz)||vis[tx][ty][tz]||!b[tx][ty][tz]) continue;
            q.push({tx,ty,tz});
            vis[tx][ty][tz]=1;
        }
    }
    return cnt*flag;
}
int count_float(){ // 搜索，找连通块。返回摔碎个数
    int sum=0;
    need_remove.clear();
    memset(vis,0,sizeof vis);
    for(int x=0;x<n;++x)
        for(int y=0;y<n;++y)
            for(int z=0;z<maxh;++z){
                if(!b[x][y][z]||vis[x][y][z]) continue;
                int num=connected_block(x,y,z);
                if(num){
                    for(auto[x,y,z]:need_remove)
                        drop(x,y,z); // 摔碎了
                    need_remove.clear();
                    sum+=num;
                }
            }
    return sum;
}
void remove_block(int x,int y,int z){
    if(!b[x][y][z]){ // 移除空气
        cout<<"BAKA CIRNO,THERE IS NO ICE_BLOCK\n";
        return;
    }
    remove(x,y,z);
    int floating=count_float();
    if(floating)
        cout<<"CIRNO REMOVED AN ICE_BLOCK,AND "<<floating<<" BLOCK(S) ARE BROKEN\n";
    else
        cout<<"CIRNO REMOVED AN ICE_BLOCK\n";
    return;
}
```

你拿到了 [$50$ 分](https://www.luogu.com.cn/record/300386338)。

## Part #5：制作冰屋

> 这个操作只会出现一次，并且只会作为最后一个操作。
>
> 一般情况下，琪露诺将放置最后的 $H_X\times H_Y$ 个冰砖，把它们放置在墙壁最高的高度 $+1$ 的那一层，形成一个屋顶。然后她移除所有多余的冰砖，接下来补好所有残缺的墙壁。
>
> 如果之前错误放置在房子内部的冰砖恰好充当了屋顶的一部分，那么就不用在这个位置再放冰砖了。

> 建造屋顶前后将会碰到两种特殊情况：
>
> 1. 琪露诺剩余的冰砖不足以建造屋顶。输出一行：`SORRY CIRNO,NOT ENOUGH ICE_BLOCK(S) TO MAKE ROOF`。
> 2. 墙壁的最高高度小于 $2$ 个方格，或者内部有效空间小于两个方格。墙壁所在的一圈不算内部空间。计算内部有效空间时请忽视错误放置的冰砖，因为它们将来要被移除。输出一行：`SORRY CIRNO,HOUSE IS TOO SMALL`。

情况一：判断 $block<H_X\times H_Y-k$ 是否成立。其中 $k$ 为之前错误放置在屋顶的冰砖个数。

情况二：如果墙壁最高高度为 $roofh$，判断 $roofh<2$ 或者 $(H_X-2)\times(H_Y-2)\times roofh<2$ 是否成立。

```cpp line-numbers
inline int space_inside(int z){
    return (l-2)*(r-2)*z;
}
int block_of_roof(int z){
    int cnt=l*r;
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y)
            cnt-=b[x][y][z];
    return cnt;
}
void make_roof(){
    int need=block_of_roof(roofh);
    if(block<need){
        cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCK(S) TO MAKE ROOF\n";
        return;
    }
    int space=space_inside(roofh);
    // cout<<roofh<<' '<<space<<'\n';
    if(roofh<2||space<2){
        cout<<"SORRY CIRNO,HOUSE IS TOO SMALL\n";
        return;
    }
    // gunmu...
}
```

接下来，建造屋顶。

```cpp line-numbers
void build_roof(int z){ // z = roofh + 1
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y)
            if(!b[x][y][z]) put(x,y,z); // 没有冰砖再放喵
    return;
}
```

> 此后，我们认为琪露诺已经造好了屋顶，接下来该移除所有多余冰砖了。

> 在移除过程中，琪露诺会尽可能让更少的冰砖摔碎。如果墙壁上某个冰砖因为移走了多余的冰砖而将要摔碎，那么她会先拆掉墙壁上的那个冰砖，然后在填补墙壁残缺时重新补回来（显然，这种行为不会影响到墙壁有无残缺的定性，但可以少损失一个冰砖）。她不会故意拆掉一个处在墙壁上且不会摔碎的冰砖。
>
> 输出两行：
>
> `K1 ICE_BLOCK(S) INSIDE THE HOUSE NEED TO BE REMOVED`。
>
> `K2 ICE_BLOCK(S) OUTSIDE THE HOUSE NEED TO BE REMOVED`。
>
> `K1` 表示房子内部错误放置的冰砖数量，`K2` 表示房子外部错误放置的冰砖数量。

> 将有可能遭遇一种特殊情况：
>
> - 琪露诺移除了所有多余的冰砖，但在移除过程中，屋顶塌陷了。输出一行：`SORRY CIRNO,HOUSE IS BROKEN WHEN REMOVING BLOCKS`。

移除过程翻译成人话：不会摔碎地移除冰砖。

求错误放置的冰砖很简单，枚举三轴坐标 $x,y,z$，$sx<x<ex,sy<y<ey$ 时在室内，否则，$x\ne sx,ex$，$y\ne sy,ey$ 时在室外。

```cpp line-numbers
inline bool at_home(int x,int y,int z){ // 在冰屋内（包括墙壁）
    return (x>=sx&&x<=ex&&y>=sy&&y<=ey&&z>=0&&z<=roofh);
}
int wrong_inside(){
    int cnt=0;
    for(int x=sx+1;x<ex;++x)
        for(int y=sy+1;y<ey;++y)
            for(int z=0;z<roofh;++z)
                if(b[x][y][z]){
                    cnt++;
                    remove(x,y,z);
                }
    return cnt;
}
int wrong_outside(){
    int cnt=0;
    for(int x=0;x<n;++x)
        for(int y=0;y<n;++y)
            for(int z=0;z<maxh;++z){
                if(at_home(x,y,z)) continue;
                if(b[x][y][z]){
                    cnt++;
                    remove(x,y,z);
                }
            }
    return cnt;
}
```

判断屋顶塌陷和判断连通块悬空的方式一样，有方块落地就没悬空。

```cpp line-numbers
bool roof_broken(int sx,int sy,int sz){
    memset(vis,0,sizeof vis);
    while(!q.empty()) q.pop();
    q.push({sx,sy,sz});
    vis[sx][sy][sz]=1;
    while(!q.empty()){
        auto[x,y,z]=q.front();
        q.pop();
        if(z==0) return 0;
        for(int i=1;i<=6;++i){
            int tx=x+ffx[i];
            int ty=y+ffy[i];
            int tz=z+ffz[i];
            if(!at_home(tx,ty,tz)||vis[tx][ty][tz]||!b[tx][ty][tz]) continue;
            q.push({tx,ty,tz});
            vis[tx][ty][tz]=1;
        }
    }
    return 1;
}
```

---

> 此后，我们认为琪露诺已经移除了所有多余的冰砖，接下来该填补墙壁的残缺了。

天坑降临。

> **墙壁有残缺的定义**是：除了宽为 $1$，高为 $2$ 的门以外，**在房子内部看外面还能看到其他缺口**。
>
> 如果**某个空位将来要作为门的一部分**，**则不属于残缺**。并且**房子只能有一个门**。
>
> 如果墙壁没有残缺，则不要填补，否则需要填补。**你需要记下墙壁是否有残缺**，之后会用到。
>
> 填补的策略是：**使用尽可能少的冰砖**，**在正确的位置填补墙壁**，**使房屋的状态不满足墙壁有残缺的定义**（即不能放置多余的冰砖，通过遮挡视线来达到目的）。在此定义下，**大多数**情况我们无需考虑四角的柱子是否完整，因为在房间里看不到。

> 将有可能遭遇一种特殊情况：
>
> - 琪露诺剩余的冰砖不足以填补**墙壁**的残缺。
>
> 输出一行：`SORRY CIRNO,NOT ENOUGH ICE_BLOCKS TO FIX THE WALL`。

读到这里，不要着急去写。因为你肯定不了解**墙壁**是什么意思。

继续往下读。

> 此后，我们认为房子被成功建成了，这时你需要输出几行内容来对房子进行评价。

> 首先输出这么一行来庆祝房子的建成：`GOOD JOB CIRNO,SUCCESSFULLY BUILT THE HOUSE`。
>
> 1. 在贴近地面的位置找不到一个宽度为 $1$，高度为 $2$ 的位置留给门。输出一行：`HOUSE HAS NO DOOR`，**然后琪露诺会尽可能利用墙壁上的残缺来开一个门**。否则，输出一行：`DOOR IS OK`。
> 2. 接下来输出一行表示填补之前墙壁的完整程度：
>    - 在之前的记录中，墙壁不完整而需要修补。输出：`WALL NEED TO BE FIXED`。
>    - 在之前的记录中，墙壁完整而无需修补。输出：`WALL IS OK`。
> 3. 接下来一行表示四角的完整程度。
>
>    - 如果四个角的柱子有不完整的地方，就输出：`CORNER NEED TO BE FIXED`。在这种情况下，如果琪露诺剩余的冰砖足够修复拐角的空缺，那么她直接会修复这个空缺。如果不够的话，她会再多收集几个冰砖，数量恰好修复这个空缺，然后修复这个空缺。否则，输出：`CORNER IS OK`。
>
> 接下来，输出一行：`CIRNO FINALLY HAS k ICE_BLOCK(S)`。`k` 表示琪露诺最后剩余的冰砖的数量。
>
> 最后，如果在之前的记录中，墙壁完整无缺，没有一个位置需要填补。房子内外都无任何多余的方块，没有一个位置需要移除。没有出现房子没门的情况，房子四角的柱子也在造屋顶前完全造好，而不是通过修补完善的。并且门恰好开在了某面墙的正中央（如果长度为偶数，中间的两个都算），输出一行：`CIRNO IS PERFECT!`。

:::info[墙壁 & 柱子的概念？]{open}
题面原话：

- **墙壁有残缺的定义**是：除了宽为 $1$，高为 $2$ 的门以外，**在房子内部看外面还能看到其他缺口**。
- 如果**某个空位将来要作为门的一部分**，**则不属于残缺**。
- 在贴近地面的位置找不到一个宽度为 $1$，高度为 $2$ 的位置留给门，琪露诺会尽可能利用墙壁上的残缺来开一个门。

根据第一句话，得出重要结论：**在房子内部看外面看到的缺口属于墙壁**。

这是何意味？

如果门开在柱子旁边，因为门不属于残缺，并且可以在屋子里透过门看到柱子，所以**靠门的柱子属于墙**。

你品。你细品。品不死你。
:::

我们先创建一个结构体 `fixing`，用于存储修补部分的答案。

```cpp line-numbers
struct fixing{
    bool block_ok; // 方块足够
    bool door_ok,wall_ok,corner_ok; // 有门，“墙壁”完整，柱子完整
    bool door_place_good; // 门的位置居中
};
```

然后把门的位置找出来。尽量找位置居中的。

如果没找到 $1\times 2$ 的门，就找一遍 $1\times 1$ 的残缺扩展成门。方块加一

如果连 $1\times 1$ 的门都没有，就在一个居中的地方凿门。方块加二。

:::info[为什么要凿门？]
题面原话：

> 在贴近地面的位置找不到一个宽度为 $1$，高度为 $2$ 的位置留给门。输出一行：`HOUSE HAS NO DOOR`，**然后琪露诺会尽可能利用墙壁上的残缺来开一个门**。

尽可能利用墙壁上的残缺开门？如果没有残缺，要不要开门？

明显是要的。题目给的信息是“尽可能利用残缺”，如果没有残缺，自然就利用不了残缺，只能硬凿了。
:::

```cpp line-numbers
inline bool iscorner(int x,int y){
    return (x==sx||x==ex)&&(y==sy||y==ey);
}
inline bool good_door(int x,int y){
    if(x==sx||x==ex)
        return (y==(sy+ey)/2||y==(sy+ey+1)/2);
    if(y==sy||y==ey)
        return (x==(sx+ex)/2||x==(sx+ex+1)/2);
    return 0;
}
fixing fix(){
    pii maybe_door={28,28};
    bool block_ok=1;
    bool door_ok=0,wall_ok=1,corner_ok=1;
    bool door_place_good=0;
    bool found_new=0;
    int wall_block=0,block_past=block;
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y){
            if(!iswall(x,y)||iscorner(x,y)) continue;
            if(!b[x][y][0]&&!b[x][y][1]){
                if(!door_place_good) maybe_door={x,y};
                door_ok=1;
                if(good_door(maybe_door.fi,maybe_door.se))
                    door_place_good=1;
            }
        }
    int door_z=0;
    if(!door_ok){
        for(int x=sx;x<=ex;++x)
            for(int y=sy;y<=ey;++y)
                for(auto z:{0,1}){
                    if(!iswall(x,y)||iscorner(x,y)) continue;
                    if(b[x][y][z]) continue;
                    if(!door_place_good){
                        maybe_door={x,y};
                        door_z=z^1; // 因为枚举的是空缺，所以取反，变为冰砖
                        found_new=1;
                    }
                    if(!door_place_good&&good_door(x,y))
                        door_place_good=1;
                }
    }
    // rool wood...
```

接下来，处理墙壁的情况。

能被看见，当且仅当旁边没有方块遮挡时成立。

```cpp line-numbers
for(int x=sx;x<=ex;++x)
    for(int y=sy;y<=ey;++y)
        for(int z=0;z<roofh;++z){
            if(!iswall(x,y)||iscorner(x,y)) break; // 纯粹的“墙壁”
            if(maybe_door.fi==x&&maybe_door.se==y&&z<2)
                continue;
            if(!b[x][y][z]){
                put(x,y,z);
                // cout<<"fixed "<<x<<' '<<y<<' '<<z<<'\n';
                wall_ok=0;
                wall_block++;
                // corner_ok=0;
            }
        }
for(auto x:{sx,ex})
    for(auto y:{sy,ey})
        for(int z=0;z<roofh;++z){
            if(!iscorner(x,y)) break; // 看做“墙壁”的柱子
            if(x==maybe_door.fi&&y==maybe_door.se&&z<2) continue; // 是门的位置，不算残缺
            if(!b[x][y][z]){
                bool visable=0; // 能在房子里面看见，属于墙壁
                int ty=(y==sy?sy+1:ey-1);
                if(!b[x][ty][z]) visable=1; // 左/右没有方块，能被看见
                int tx=(x==sx?sx+1:ex-1);
                if(!b[tx][y][z]) visable=1; // 前/后没有方块，能被看见
                if(visable){
                    put(x,y,z);
                    wall_block++; // 修墙壁所需要的方块数
                    wall_ok=0; // 墙壁，你自由子..
                }
            }
        }
```

你猜我在凿门的时候为什么不把方块收走：

> 注意：判断墙壁是否有残缺时，候选的开门位如果被方块堵住，在当时还未被清空。"能看到残缺"以当时的情况作为判断依据。

所以，凿门操作只能在处理完“看做墙壁的柱子”之后进行。

```cpp
if(!door_ok&&found_new) // 没有门，找到了 1*1 的
    remove(maybe_door.fi,maybe_door.se,door_z);
else if(!door_ok){ // 硬凿个 1*2 的
    remove(ex,(sy+ey)/2,0);
    remove(ex,(sy+ey)/2,1);
    maybe_door={ex,(sy+ey)/2};
    door_place_good=1;
}
```

处理柱子。

```cpp line-numbers
for(auto x:{sx,ex})
    for(auto y:{sy,ey})
        for(int z=0;z<roofh;++z){
            if(maybe_door.fi==x&&maybe_door.se==y&&z<2) // 是门
                continue;
            if(!b[x][y][z]){
                corner_ok=0;
                put(x,y,z);
            }
        }
```

最后，把状态整合起来，作为函数的返回值。

```cpp line-numbers
if(wall_block>block_past) block_ok=0; // 修墙壁的方块不够
return (fixing){block_ok,door_ok,wall_ok,corner_ok,door_place_good};
```

终于做完了，开心开心。

:::success[AC code & [record](https://www.luogu.com.cn/record/302176547)]
```cpp line-numbers
#include <bits/stdc++.h>
#define pii pair<int,int>
#define fi first
#define se second
typedef long long ll;
using namespace std;
constexpr int N=20+10;
constexpr int fx[]={-1,-1,0,1,1,1,0,-1};
constexpr int fy[]={0,-1,-1,-1,0,1,1,1};
constexpr int ffx[]={0,-1,0,0,1,0,0};
constexpr int ffy[]={0,0,-1,0,0,1,0};
constexpr int ffz[]={0,0,0,-1,0,0,1};
int n,maxh;
int hx,hy,l,r;
int sx,sy,ex,ey;
int T;
int block;
int roofh;
int snow[N][N],b[N][N][N];
int blockh[N];
bool vis[N][N][N];
struct node{
    int x,y,z;
};
queue<node> q;
vector<node> need_remove;
struct fixing{
    bool block_ok;
    bool door_ok,wall_ok,corner_ok;
    bool door_place_good;
};
string opt;
inline bool check(int x,int y){
    return (x>=0&&x<n&&y>=0&&y<n&&!b[x][y][0]);
}
inline bool chick(int x,int y,int z){
    return (x>=0&&x<n&&y>=0&&y<n&&z>=0&&z<maxh);
}
inline bool depend(int x,int y,int z){
    for(int i=1;i<=6;++i){
        int tx=x+ffx[i];
        int ty=y+ffy[i];
        int tz=z+ffz[i];
        if(chick(tx,ty,tz)&&b[tx][ty][tz])
            return 1;
    }
    return 0;
}
inline bool at_home(int x,int y,int z){
    return (x>=sx&&x<=ex&&y>=sy&&y<=ey&&z>=0&&z<=roofh);
}
inline bool iswall(int x,int y){
    return ((x==sx||x==ex)&&(y>=sy&&y<=ey))||((y==sy||y==ey)&&(x>=sx&&x<=ex));
}
inline bool good_door(int x,int y){
    if(x==sx||x==ex)
        return (y==(sy+ey)/2||y==(sy+ey+1)/2);
    if(y==sy||y==ey)
        return (x==(sx+ex)/2||x==(sx+ex+1)/2);
    return 0;
}
inline bool iscorner(int x,int y){
    return (x==sx||x==ex)&&(y==sy||y==ey);
}
void put(int x,int y,int z){
    b[x][y][z]=1;
    if(!z) snow[x][y]=0;
    block--;
    return;
}
void update_h(int z){
    blockh[z]--;
    if(z==roofh&&!blockh[z])
        while(roofh>0&&!blockh[roofh])
            roofh--;
    return;
}
void remove(int x,int y,int z){
    b[x][y][z]=0;
    if(iswall(x,y)) update_h(z+1);
    block++;
    return;
}
void drop(int x,int y,int z){
    b[x][y][z]=0;
    if(iswall(x,y)) update_h(z+1);
    return;
}
int connected_block(int x,int y,int z){
    need_remove.clear();
    while(!q.empty()) q.pop();
    q.push({x,y,z});
    vis[x][y][z]=1;
    int cnt=0;
    int flag=1;
    while(!q.empty()){
        auto[x,y,z]=q.front();
        q.pop();
        cnt++;
        need_remove.push_back({x,y,z});
        if(!z) flag=0;
        for(int i=1;i<=6;++i){
            int tx=x+ffx[i];
            int ty=y+ffy[i];
            int tz=z+ffz[i];
            if(!chick(tx,ty,tz)||vis[tx][ty][tz]||!b[tx][ty][tz]) continue;
            q.push({tx,ty,tz});
            vis[tx][ty][tz]=1;
        }
    }
    return cnt*flag;
}
int count_float(){
    int sum=0;
    need_remove.clear();
    memset(vis,0,sizeof vis);
    for(int x=0;x<n;++x)
        for(int y=0;y<n;++y)
            for(int z=0;z<maxh;++z){
                if(!b[x][y][z]||vis[x][y][z]) continue;
                int num=connected_block(x,y,z);
                if(num){
                    for(auto[x,y,z]:need_remove)
                        drop(x,y,z);
                    need_remove.clear();
                    sum+=num;
                }
            }
    return sum;
}
int block_of_roof(int z){
    int cnt=l*r;
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y)
            cnt-=b[x][y][z];
    return cnt;
}
int space_inside(int z){
    return (l-2)*(r-2)*z;
}
void build_roof(int z){
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y)
            if(!b[x][y][z]) put(x,y,z);
    return;
}
int wrong_inside(){
    int cnt=0;
    for(int x=sx+1;x<ex;++x)
        for(int y=sy+1;y<ey;++y)
            for(int z=0;z<roofh;++z)
                if(b[x][y][z]){
                    cnt++;
                    remove(x,y,z);
                }
    return cnt;
}
int wrong_outside(){
    int cnt=0;
    for(int x=0;x<n;++x)
        for(int y=0;y<n;++y)
            for(int z=0;z<maxh;++z){
                if(at_home(x,y,z)) continue;
                if(b[x][y][z]){
                    cnt++;
                    remove(x,y,z);
                }
            }
    return cnt;
}
bool roof_broken(int sx,int sy,int sz){
    memset(vis,0,sizeof vis);
    while(!q.empty()) q.pop();
    q.push({sx,sy,sz});
    vis[sx][sy][sz]=1;
    while(!q.empty()){
        auto[x,y,z]=q.front();
        q.pop();
        if(z==0){
            return 0;
        }
        for(int i=1;i<=6;++i){
            int tx=x+ffx[i];
            int ty=y+ffy[i];
            int tz=z+ffz[i];
            if(!at_home(tx,ty,tz)||vis[tx][ty][tz]||!b[tx][ty][tz]) continue;
            q.push({tx,ty,tz});
            vis[tx][ty][tz]=1;
        }
    }
    return 1;
}
fixing fix(){
    pii maybe_door={28,28};
    bool block_ok=1;
    bool door_ok=0,wall_ok=1,corner_ok=1;
    bool door_place_good=0;
    bool found_new=0;
    int wall_block=0,block_past=block;
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y){
            if(!iswall(x,y)||iscorner(x,y)) continue;
            if(!b[x][y][0]&&!b[x][y][1]){
                if(!door_place_good) maybe_door={x,y};
                door_ok=1;
                if(good_door(maybe_door.fi,maybe_door.se))
                    door_place_good=1;
            }
        }
    int door_z=0;
    if(!door_ok){
        for(int x=sx;x<=ex;++x)
            for(int y=sy;y<=ey;++y)
                for(auto z:{0,1}){
                    if(!iswall(x,y)||iscorner(x,y)) continue;
                    if(b[x][y][z]) continue;
                    if(!door_place_good){
                        maybe_door={x,y};
                        door_z=z^1;
                        found_new=1;
                    }
                    if(!door_place_good&&good_door(x,y))
                        door_place_good=1;
                }
    }
    for(int x=sx;x<=ex;++x)
        for(int y=sy;y<=ey;++y)
            for(int z=0;z<roofh;++z){
                if(!iswall(x,y)||iscorner(x,y)) break;
                if(maybe_door.fi==x&&maybe_door.se==y&&z<2)
                    continue;
                if(!b[x][y][z]){
                    put(x,y,z);
                    wall_ok=0;
                    wall_block++;
                }
            }
    for(auto x:{sx,ex})
        for(auto y:{sy,ey})
            for(int z=0;z<roofh;++z){
                if(x==maybe_door.fi&&y==maybe_door.se&&z<2) continue;
                if(!b[x][y][z]){
                    bool visable=0;
                    int ty=(y==sy?sy+1:ey-1);
                    if(!b[x][ty][z]) visable=1;
                    int tx=(x==sx?sx+1:ex-1);
                    if(!b[tx][y][z]) visable=1;
                    if(visable){
                        put(x,y,z);
                        wall_block++;
                        wall_ok=0;
                    }
                }
            }
    if(!door_ok&&found_new)
        remove(maybe_door.fi,maybe_door.se,door_z);
    else if(!door_ok){
        remove(ex,(sy+ey)/2,0);
        remove(ex,(sy+ey)/2,1);
        maybe_door={ex,(sy+ey)/2};
        door_place_good=1;
    }
    for(auto x:{sx,ex})
        for(auto y:{sy,ey})
            for(int z=0;z<roofh;++z){
                if(maybe_door.fi==x&&maybe_door.se==y&&z<2)
                    continue;
                if(!b[x][y][z]){
                    corner_ok=0;
                    put(x,y,z);
                }
            }
    if(wall_block>block_past) block_ok=0;
    return (fixing){block_ok,door_ok,wall_ok,corner_ok,door_place_good};
}
void ice_barrage(int x,int y,int d,int s){
    int ans=0;
    s++;
    while(check(x,y)&&s){
        ans+=(!b[x][y][0]&&snow[x][y]<=3);
        snow[x][y]=min(snow[x][y]+1,4);
        x+=fx[d];
        y+=fy[d];
        s--;
    }
    cout<<"CIRNO FREEZED "<<ans<<" BLOCK(S)\n";
    return;
}
void make_block(){
    int cnt=0;
    for(int x=0;x<n;++x)
        for(int y=0;y<n;++y)
            if(!b[x][y][0]&&snow[x][y]==4){
                cnt++;
                snow[x][y]=0;
            }
    block+=cnt;
    cout<<"CIRNO MADE "<<cnt<<" ICE BLOCK(S),NOW SHE HAS "<<block<<" ICE BLOCK(S)\n";
    return;
}
void put_block(int x,int y,int z){
    if(!block){
        cout<<"CIRNO HAS NO ICE_BLOCK\n";
        return;
    }
    if(b[x][y][z]||(z>0&&!depend(x,y,z))){
        cout<<"BAKA CIRNO,CAN'T PUT HERE\n";
        return;
    }
    if(x<sx||x>ex||y<sy||y>ey){
        cout<<"CIRNO MISSED THE PLACE\n";
        put(x,y,z);
        return;
    }
    if(x>sx&&x<ex&&y>sy&&y<ey){
        cout<<"CIRNO PUT AN ICE_BLOCK INSIDE THE HOUSE\n";
        put(x,y,z);
        roofh=max(roofh,(z+1)*iswall(x,y));
        blockh[z+1]+=iswall(x,y);
        return;
    }
    put(x,y,z);
    roofh=max(roofh,(z+1)*iswall(x,y));
    blockh[z+1]+=iswall(x,y);
    cout<<"CIRNO SUCCESSFULLY PUT AN ICE_BLOCK,NOW SHE HAS "<<block<<" ICE_BLOCK(S)\n";
    return;
}
void remove_block(int x,int y,int z){
    if(!b[x][y][z]){
        cout<<"BAKA CIRNO,THERE IS NO ICE_BLOCK\n";
        return;
    }
    remove(x,y,z);
    int floating=count_float();
    if(floating)
        cout<<"CIRNO REMOVED AN ICE_BLOCK,AND "<<floating<<" BLOCK(S) ARE BROKEN\n";
    else
        cout<<"CIRNO REMOVED AN ICE_BLOCK\n";
    return;
}
void make_roof(){
    int need=block_of_roof(roofh);
    if(block<need){
        cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCK(S) TO MAKE ROOF\n";
        return;
    }
    int space=space_inside(roofh);
    if(roofh<2||space<2){
        cout<<"SORRY CIRNO,HOUSE IS TOO SMALL\n";
        return;
    }
    build_roof(roofh);
    int inside=wrong_inside();
    int outside=wrong_outside();
    cout<<inside<<" ICE_BLOCK(S) INSIDE THE HOUSE NEED TO BE REMOVED\n";
    cout<<outside<<" ICE_BLOCK(S) OUTSIDE THE HOUSE NEED TO BE REMOVED\n";
    memset(vis,0,sizeof vis);
    if(roof_broken(sx,sy,roofh)){
        cout<<"SORRY CIRNO,HOUSE IS BROKEN WHEN REMOVING BLOCKS\n";
        return;
    }
    auto[block_ok,door_ok,wall_ok,corner_ok,door_place_good]=fix();
    if(!block_ok){
        cout<<"SORRY CIRNO,NOT ENOUGH ICE_BLOCKS TO FIX THE WALL\n";
        return;
    }
    cout<<"GOOD JOB CIRNO,SUCCESSFULLY BUILT THE HOUSE\n";
    if(door_ok)
        cout<<"DOOR IS OK\n";
    else
        cout<<"HOUSE HAS NO DOOR\n";
    if(wall_ok)
        cout<<"WALL IS OK\n";
    else
        cout<<"WALL NEED TO BE FIXED\n";
    if(corner_ok)
        cout<<"CORNER IS OK\n";
    else
        cout<<"CORNER NEED TO BE FIXED\n";
    cout<<"CIRNO FINALLY HAS "<<max(0,block)<<" ICE_BLOCK(S)\n";
    if(wall_ok&&!inside&&!outside&&door_ok&&corner_ok&&door_place_good)
        cout<<"CIRNO IS PERFECT!\n";
    return;
}
void solve(const string &opt){
    if(opt=="ICE_BARRAGE"){
        int x,y,d,s;
        cin>>x>>y>>d>>s;
        ice_barrage(x,y,d,s);
    }
    if(opt=="MAKE_ICE_BLOCK"){
        make_block();
    }
    if(opt=="PUT_ICE_BLOCK"){
        int x,y,h;
        cin>>x>>y>>h;
        put_block(x,y,h);
    }
    if(opt=="REMOVE_ICE_BLOCK"){
        int x,y,h;
        cin>>x>>y>>h;
        remove_block(x,y,h);
    }
    if(opt=="MAKE_ROOF"){
        make_roof();
    }
    return;
}
int main(){
    ios::sync_with_stdio(false),cin.tie(0),cout.tie(0);
    cin>>n;
    cin>>maxh;
    cin>>hx>>hy>>l>>r;
    sx=hx,sy=hy;
    ex=hx+l-1,ey=hy+r-1;
    cin>>T;
    while(T--){
        cin>>opt;
        solve(opt);
    }
    return 0;
}
/*
talk is cheap, let me ac.
*/
```
:::

# Step 09 — Original Smali component implementation audit

- Original APK SHA-256: 237dcd34ededfcd1da4bf852ff5de41a238e595fdfe99f12b238b5260af178b8
- Source release: efootxi-reference-v2.1
- Disassembler: pinned baksmali 3.0.10
- Scope: four Android components, five generated lambda classes, and DEX-wide references


## org/efootballrevival/runtimeprobe/GatewayBootActivity.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali
```smali
.class public final Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
.super Landroid/app/Activity;
.source "GatewayBootActivity.java"


# direct methods
.method public constructor <init>()V
    .registers 1

    invoke-direct {p0}, Landroid/app/Activity;-><init>()V

    return-void
.end method


# virtual methods
.method synthetic lambda$onCreate$0$org-efootballrevival-runtimeprobe-GatewayBootActivity()V
    .registers 1

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->ready(Landroid/app/Activity;)V

    return-void
.end method

.method synthetic lambda$onCreate$1$org-efootballrevival-runtimeprobe-GatewayBootActivity(Landroid/content/DialogInterface;I)V
    .registers 3

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->finish()V

    return-void
.end method

.method synthetic lambda$onCreate$2$org-efootballrevival-runtimeprobe-GatewayBootActivity(Ljava/lang/Throwable;)V
    .registers 2

    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->showFailure(Landroid/app/Activity;Ljava/lang/Throwable;)V

    return-void
.end method

.method synthetic lambda$onCreate$3$org-efootballrevival-runtimeprobe-GatewayBootActivity()V
    .registers 4

    :try_start_0
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->prepare(Landroid/content/Context;)V

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->start(Landroid/content/Context;)V

    invoke-static {}, Lorg/efootballrevival/bootstrap/GatewayGuard;->health()V

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GameProjectFiles;->prepare(Landroid/content/Context;)V

    new-instance v0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;

    invoke-direct {v0, p0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;-><init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V

    invoke-virtual {p0, v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->runOnUiThread(Ljava/lang/Runnable;)V
    :try_end_14
    .catchall {:try_start_0 .. :try_end_14} :catchall_15

    goto :goto_25

    :catchall_15
    move-exception v0

    const-string v1, "EFOOTBALL_GATEWAY"

    const-string v2, "startup failed"

    invoke-static {v1, v2, v0}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    new-instance v1, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;

    invoke-direct {v1, p0, v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;-><init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;Ljava/lang/Throwable;)V

    invoke-virtual {p0, v1}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->runOnUiThread(Ljava/lang/Runnable;)V

    :goto_25
    return-void
.end method

.method public onCreate(Landroid/os/Bundle;)V
    .registers 6

    invoke-super {p0, p1}, Landroid/app/Activity;->onCreate(Landroid/os/Bundle;)V

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->intercept(Landroid/app/Activity;)Z

    move-result v0

    if-eqz v0, :cond_a

    return-void

    :cond_a
    new-instance v0, Landroid/widget/TextView;

    invoke-direct {v0, p0}, Landroid/widget/TextView;-><init>(Landroid/content/Context;)V

    const-string v1, "\u6b63\u5728\u51c6\u5907\u672c\u5730\u5b58\u6863\u2026"

    invoke-virtual {v0, v1}, Landroid/widget/TextView;->setText(Ljava/lang/CharSequence;)V

    const/16 v1, 0x11

    invoke-virtual {v0, v1}, Landroid/widget/TextView;->setGravity(I)V

    invoke-virtual {p0, v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->setContentView(Landroid/view/View;)V

    new-instance v1, Ljava/lang/Thread;

    new-instance v2, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;

    invoke-direct {v2, p0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;-><init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V

    const-string v3, "gateway-bootstrap"

    invoke-direct {v1, v2, v3}, Ljava/lang/Thread;-><init>(Ljava/lang/Runnable;Ljava/lang/String;)V

    invoke-virtual {v1}, Ljava/lang/Thread;->start()V

    return-void
.end method

.method public onDestroy()V
    .registers 1

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->onDestroy(Landroid/app/Activity;)V

    invoke-super {p0}, Landroid/app/Activity;->onDestroy()V

    return-void
.end method

.method public onPause()V
    .registers 1

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->onPause(Landroid/app/Activity;)V

    invoke-super {p0}, Landroid/app/Activity;->onPause()V

    return-void
.end method

.method public onResume()V
    .registers 1

    invoke-super {p0}, Landroid/app/Activity;->onResume()V

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->onResume(Landroid/app/Activity;)V

    return-void
.end method

.method public onWindowFocusChanged(Z)V
    .registers 2

    invoke-super {p0, p1}, Landroid/app/Activity;->onWindowFocusChanged(Z)V

    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->onWindowFocusChanged(Landroid/app/Activity;Z)V

    return-void
.end method
```

## org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali
```smali
.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Landroid/content/DialogInterface$OnClickListener;


# instance fields
.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;


# direct methods
.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
    .registers 2

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    return-void
.end method


# virtual methods
.method public final onClick(Landroid/content/DialogInterface;I)V
    .registers 4

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    invoke-virtual {v0, p1, p2}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$1$org-efootballrevival-runtimeprobe-GatewayBootActivity(Landroid/content/DialogInterface;I)V

    return-void
.end method
```

## org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali
```smali
.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/lang/Runnable;


# instance fields
.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;


# direct methods
.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
    .registers 2

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    return-void
.end method


# virtual methods
.method public final run()V
    .registers 2

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    invoke-virtual {v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$3$org-efootballrevival-runtimeprobe-GatewayBootActivity()V

    return-void
.end method
```

## org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali
```smali
.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/lang/Runnable;


# instance fields
.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;


# direct methods
.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
    .registers 2

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    return-void
.end method


# virtual methods
.method public final run()V
    .registers 2

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    invoke-virtual {v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$0$org-efootballrevival-runtimeprobe-GatewayBootActivity()V

    return-void
.end method
```

## org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali
```smali
.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/lang/Runnable;


# instance fields
.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

.field public final synthetic f$1:Ljava/lang/Throwable;


# direct methods
.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;Ljava/lang/Throwable;)V
    .registers 3

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    iput-object p2, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$1:Ljava/lang/Throwable;

    return-void
.end method


# virtual methods
.method public final run()V
    .registers 3

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;

    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$1:Ljava/lang/Throwable;

    invoke-virtual {v0, v1}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$2$org-efootballrevival-runtimeprobe-GatewayBootActivity(Ljava/lang/Throwable;)V

    return-void
.end method
```

## org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali
```smali
.class public final Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;
.super Landroid/app/Service;
.source "EmbeddedGatewayService.java"


# static fields
.field private static final TAG:Ljava/lang/String; = "EFOOTBALL_GATEWAY"


# direct methods
.method public constructor <init>()V
    .registers 1

    invoke-direct {p0}, Landroid/app/Service;-><init>()V

    return-void
.end method


# virtual methods
.method synthetic lambda$onCreate$0$org-efootballrevival-runtimeprobe-EmbeddedGatewayService()V
    .registers 4

    :try_start_0
    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;->getApplicationContext()Landroid/content/Context;

    move-result-object v0

    invoke-static {v0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->ensureStarted(Landroid/content/Context;)V
    :try_end_7
    .catchall {:try_start_0 .. :try_end_7} :catchall_8

    goto :goto_10

    :catchall_8
    move-exception v0

    const-string v1, "EFOOTBALL_GATEWAY"

    const-string v2, "embedded gateway startup failed"

    invoke-static {v1, v2, v0}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    :goto_10
    return-void
.end method

.method public onBind(Landroid/content/Intent;)Landroid/os/IBinder;
    .registers 3

    const/4 v0, 0x0

    return-object v0
.end method

.method public onCreate()V
    .registers 4

    invoke-super {p0}, Landroid/app/Service;->onCreate()V

    new-instance v0, Ljava/lang/Thread;

    new-instance v1, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;

    invoke-direct {v1, p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;-><init>(Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;)V

    const-string v2, "gateway-service"

    invoke-direct {v0, v1, v2}, Ljava/lang/Thread;-><init>(Ljava/lang/Runnable;Ljava/lang/String;)V

    invoke-virtual {v0}, Ljava/lang/Thread;->start()V

    return-void
.end method

.method public onStartCommand(Landroid/content/Intent;II)I
    .registers 5

    const/4 v0, 0x1

    return v0
.end method
```

## org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali
```smali
.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/lang/Runnable;


# instance fields
.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;


# direct methods
.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;)V
    .registers 2

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;

    return-void
.end method


# virtual methods
.method public final run()V
    .registers 2

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;

    invoke-virtual {v0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;->lambda$onCreate$0$org-efootballrevival-runtimeprobe-EmbeddedGatewayService()V

    return-void
.end method
```

## org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali

**DEX file:** classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali
```smali
.class public final Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;
.super Landroid/provider/DocumentsProvider;
.source "ResourceDocumentsProvider.java"


# static fields
.field private static final DOC_COLUMNS:[Ljava/lang/String;

.field private static final ROOT_COLUMNS:[Ljava/lang/String;


# instance fields
.field private final roots:Ljava/util/Map;
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "Ljava/util/Map<",
            "Ljava/lang/String;",
            "Ljava/io/File;",
            ">;"
        }
    .end annotation
.end field


# direct methods
.method static constructor <clinit>()V
    .registers 11

    const/4 v0, 0x6

    new-array v1, v0, [Ljava/lang/String;

    const-string v2, "root_id"

    const/4 v3, 0x0

    aput-object v2, v1, v3

    const/4 v2, 0x1

    const-string v4, "document_id"

    aput-object v4, v1, v2

    const-string v5, "title"

    const/4 v6, 0x2

    aput-object v5, v1, v6

    const/4 v5, 0x3

    const-string v7, "flags"

    aput-object v7, v1, v5

    const-string v8, "mime_types"

    const/4 v9, 0x4

    aput-object v8, v1, v9

    const-string v8, "available_bytes"

    const/4 v10, 0x5

    aput-object v8, v1, v10

    sput-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->ROOT_COLUMNS:[Ljava/lang/String;

    new-array v0, v0, [Ljava/lang/String;

    aput-object v4, v0, v3

    const-string v1, "_display_name"

    aput-object v1, v0, v2

    const-string v1, "mime_type"

    aput-object v1, v0, v6

    aput-object v7, v0, v5

    const-string v1, "_size"

    aput-object v1, v0, v9

    const-string v1, "last_modified"

    aput-object v1, v0, v10

    sput-object v0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->DOC_COLUMNS:[Ljava/lang/String;

    return-void
.end method

.method public constructor <init>()V
    .registers 2

    invoke-direct {p0}, Landroid/provider/DocumentsProvider;-><init>()V

    new-instance v0, Ljava/util/LinkedHashMap;

    invoke-direct {v0}, Ljava/util/LinkedHashMap;-><init>()V

    iput-object v0, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    return-void
.end method

.method private add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V
    .registers 15

    const/4 v0, 0x0

    if-eqz p4, :cond_c

    invoke-virtual {p4}, Ljava/io/File;->isDirectory()Z

    move-result v1

    if-eqz v1, :cond_a

    goto :goto_c

    :cond_a
    move v1, v0

    goto :goto_d

    :cond_c
    :goto_c
    const/4 v1, 0x1

    :goto_d
    if-nez p4, :cond_11

    move v2, v0

    goto :goto_17

    :cond_11
    if-eqz v1, :cond_16

    const/16 v2, 0x8

    goto :goto_17

    :cond_16
    const/4 v2, 0x2

    :goto_17
    nop

    if-eqz p4, :cond_24

    const/16 v3, 0x2f

    invoke-virtual {p2, v3}, Ljava/lang/String;->indexOf(I)I

    move-result v3

    if-ltz v3, :cond_24

    or-int/lit8 v2, v2, 0x44

    :cond_24
    invoke-virtual {p1}, Landroid/database/MatrixCursor;->newRow()Landroid/database/MatrixCursor$RowBuilder;

    move-result-object v3

    invoke-virtual {p1}, Landroid/database/MatrixCursor;->getColumnNames()[Ljava/lang/String;

    move-result-object v4

    array-length v5, v4

    :goto_2d
    if-ge v0, v5, :cond_a3

    aget-object v6, v4, v0

    const-string v7, "document_id"

    invoke-virtual {v7, v6}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    if-eqz v7, :cond_3d

    invoke-virtual {v3, p2}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_a0

    :cond_3d
    const-string v7, "_display_name"

    invoke-virtual {v7, v6}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    if-eqz v7, :cond_49

    invoke-virtual {v3, p3}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_a0

    :cond_49
    const-string v7, "mime_type"

    invoke-virtual {v7, v6}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    if-eqz v7, :cond_5c

    if-eqz v1, :cond_56

    const-string v7, "vnd.android.document/directory"

    goto :goto_58

    :cond_56
    const-string v7, "application/octet-stream"

    :goto_58
    invoke-virtual {v3, v7}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_a0

    :cond_5c
    const-string v7, "flags"

    invoke-virtual {v7, v6}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    if-eqz v7, :cond_6c

    invoke-static {v2}, Ljava/lang/Integer;->valueOf(I)Ljava/lang/Integer;

    move-result-object v7

    invoke-virtual {v3, v7}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_a0

    :cond_6c
    const-string v7, "_size"

    invoke-virtual {v7, v6}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    const-wide/16 v8, 0x0

    if-eqz v7, :cond_85

    if-nez p4, :cond_79

    goto :goto_7d

    :cond_79
    invoke-virtual {p4}, Ljava/io/File;->length()J

    move-result-wide v8

    :goto_7d
    invoke-static {v8, v9}, Ljava/lang/Long;->valueOf(J)Ljava/lang/Long;

    move-result-object v7

    invoke-virtual {v3, v7}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_a0

    :cond_85
    const-string v7, "last_modified"

    invoke-virtual {v7, v6}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    if-eqz v7, :cond_9c

    if-nez p4, :cond_90

    goto :goto_94

    :cond_90
    invoke-virtual {p4}, Ljava/io/File;->lastModified()J

    move-result-wide v8

    :goto_94
    invoke-static {v8, v9}, Ljava/lang/Long;->valueOf(J)Ljava/lang/Long;

    move-result-object v7

    invoke-virtual {v3, v7}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_a0

    :cond_9c
    const/4 v7, 0x0

    invoke-virtual {v3, v7}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    :goto_a0
    add-int/lit8 v0, v0, 0x1

    goto :goto_2d

    :cond_a3
    return-void
.end method

.method private existing(Ljava/lang/String;)Ljava/io/File;
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->resolve(Ljava/lang/String;)Ljava/io/File;

    move-result-object v0

    invoke-virtual {v0}, Ljava/io/File;->exists()Z

    move-result v1

    if-eqz v1, :cond_b

    return-object v0

    :cond_b
    new-instance v1, Ljava/io/FileNotFoundException;

    new-instance v2, Ljava/lang/StringBuilder;

    invoke-direct {v2}, Ljava/lang/StringBuilder;-><init>()V

    const-string v3, "document does not exist: "

    invoke-virtual {v2, v3}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v2

    invoke-virtual {v2, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v2

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v2

    invoke-direct {v1, v2}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v1
.end method

.method private notifyChildren(Ljava/lang/String;)V
    .registers 5

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v0

    invoke-virtual {v0}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;

    move-result-object v0

    new-instance v1, Ljava/lang/StringBuilder;

    invoke-direct {v1}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v2

    invoke-virtual {v2}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v2

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    const-string v2, ".documents"

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    invoke-static {v1, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;

    move-result-object v1

    const/4 v2, 0x0

    invoke-virtual {v0, v1, v2}, Landroid/content/ContentResolver;->notifyChange(Landroid/net/Uri;Landroid/database/ContentObserver;)V

    return-void
.end method

.method private resolve(Ljava/lang/String;)Ljava/io/File;
    .registers 10
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    if-eqz p1, :cond_7c

    :try_start_2
    const-string v0, "root"

    invoke-virtual {p1, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-nez v0, :cond_7c

    const/16 v0, 0x2f

    invoke-virtual {p1, v0}, Ljava/lang/String;->indexOf(I)I

    move-result v0

    if-gez v0, :cond_14

    move-object v1, p1

    goto :goto_19

    :cond_14
    const/4 v1, 0x0

    invoke-virtual {p1, v1, v0}, Ljava/lang/String;->substring(II)Ljava/lang/String;

    move-result-object v1

    :goto_19
    const-string v2, "files"

    invoke-virtual {v1, v2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v2

    if-eqz v2, :cond_2a

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v2

    invoke-virtual {v2}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v2

    goto :goto_32

    :cond_2a
    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    invoke-interface {v2, v1}, Ljava/util/Map;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object v2

    check-cast v2, Ljava/io/File;

    :goto_32
    if-eqz v2, :cond_74

    if-gez v0, :cond_38

    move-object v3, v2

    goto :goto_43

    :cond_38
    new-instance v3, Ljava/io/File;

    add-int/lit8 v4, v0, 0x1

    invoke-virtual {p1, v4}, Ljava/lang/String;->substring(I)Ljava/lang/String;

    move-result-object v4

    invoke-direct {v3, v2, v4}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    :goto_43
    invoke-virtual {v2}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v4

    invoke-virtual {v3}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v5

    invoke-virtual {v5, v4}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-nez v6, :cond_73

    new-instance v6, Ljava/lang/StringBuilder;

    invoke-direct {v6}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v6, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v6

    sget-object v7, Ljava/io/File;->separator:Ljava/lang/String;

    invoke-virtual {v6, v7}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v6

    invoke-virtual {v6}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v5, v6}, Ljava/lang/String;->startsWith(Ljava/lang/String;)Z

    move-result v6

    if-eqz v6, :cond_6b

    goto :goto_73

    :cond_6b
    new-instance v6, Ljava/io/IOException;

    const-string v7, "invalid document path"

    invoke-direct {v6, v7}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v6

    :cond_73
    :goto_73
    return-object v3

    :cond_74
    new-instance v3, Ljava/io/IOException;

    const-string v4, "unknown root"

    invoke-direct {v3, v4}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v3

    :cond_7c
    new-instance v0, Ljava/io/IOException;

    const-string v1, "virtual root"

    invoke-direct {v0, v1}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v0
    :try_end_84
    .catch Ljava/io/IOException; {:try_start_2 .. :try_end_84} :catch_84

    :catch_84
    move-exception v0

    new-instance v1, Ljava/io/FileNotFoundException;

    const-string v2, "invalid document id"

    invoke-direct {v1, v2}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v1
.end method

.method private validateName(Ljava/lang/String;)V
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    if-eqz p1, :cond_28

    invoke-virtual {p1}, Ljava/lang/String;->isEmpty()Z

    move-result v0

    if-nez v0, :cond_28

    const-string v0, "/"

    invoke-virtual {p1, v0}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v0

    if-nez v0, :cond_28

    const/4 v0, 0x0

    invoke-virtual {p1, v0}, Ljava/lang/String;->indexOf(I)I

    move-result v0

    if-gez v0, :cond_28

    const-string v0, "."

    invoke-virtual {p1, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-nez v0, :cond_28

    const-string v0, ".."

    invoke-virtual {p1, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-nez v0, :cond_28

    return-void

    :cond_28
    new-instance v0, Ljava/io/FileNotFoundException;

    const-string v1, "invalid name"

    invoke-direct {v0, v1}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v0
.end method


# virtual methods
.method public createDocument(Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
    .registers 10
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    invoke-direct {p0, p3}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->validateName(Ljava/lang/String;)V

    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v0

    invoke-virtual {v0}, Ljava/io/File;->isDirectory()Z

    move-result v1

    if-eqz v1, :cond_69

    new-instance v1, Ljava/lang/StringBuilder;

    invoke-direct {v1}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v1, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    const-string v2, "/"

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    invoke-virtual {v1, p3}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    invoke-direct {p0, v1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->resolve(Ljava/lang/String;)Ljava/io/File;

    move-result-object v2

    :try_start_28
    const-string v3, "vnd.android.document/directory"

    invoke-virtual {v3, p2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    invoke-virtual {v2}, Ljava/io/File;->exists()Z

    move-result v4

    if-eqz v4, :cond_43

    invoke-virtual {v2}, Ljava/io/File;->isDirectory()Z

    move-result v4

    if-ne v4, v3, :cond_3b

    goto :goto_52

    :cond_3b
    new-instance v4, Ljava/io/IOException;

    const-string v5, "existing document type mismatch"

    invoke-direct {v4, v5}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v4

    :cond_43
    if-eqz v3, :cond_4c

    invoke-virtual {v2}, Ljava/io/File;->mkdir()Z

    move-result v4

    if-eqz v4, :cond_56

    goto :goto_52

    :cond_4c
    invoke-virtual {v2}, Ljava/io/File;->createNewFile()Z

    move-result v4

    if-eqz v4, :cond_56

    :goto_52
    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->notifyChildren(Ljava/lang/String;)V

    return-object v1

    :cond_56
    new-instance v4, Ljava/io/IOException;

    const-string v5, "create failed"

    invoke-direct {v4, v5}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v4
    :try_end_5e
    .catch Ljava/io/IOException; {:try_start_28 .. :try_end_5e} :catch_5e

    :catch_5e
    move-exception v3

    new-instance v4, Ljava/io/FileNotFoundException;

    invoke-virtual {v3}, Ljava/io/IOException;->toString()Ljava/lang/String;

    move-result-object v5

    invoke-direct {v4, v5}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v4

    :cond_69
    new-instance v1, Ljava/io/FileNotFoundException;

    const-string v2, "parent is not a directory"

    invoke-direct {v1, v2}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v1
.end method

.method public deleteDocument(Ljava/lang/String;)V
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    const/16 v0, 0x2f

    invoke-virtual {p1, v0}, Ljava/lang/String;->indexOf(I)I

    move-result v1

    if-ltz v1, :cond_1f

    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v1

    invoke-virtual {v1}, Ljava/io/File;->delete()Z

    move-result v1

    if-eqz v1, :cond_1f

    const/4 v1, 0x0

    invoke-virtual {p1, v0}, Ljava/lang/String;->lastIndexOf(I)I

    move-result v0

    invoke-virtual {p1, v1, v0}, Ljava/lang/String;->substring(II)Ljava/lang/String;

    move-result-object v0

    invoke-direct {p0, v0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->notifyChildren(Ljava/lang/String;)V

    return-void

    :cond_1f
    new-instance v0, Ljava/io/FileNotFoundException;

    const-string v1, "delete failed (directory must be empty)"

    invoke-direct {v0, v1}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v0
.end method

.method public isChildDocument(Ljava/lang/String;Ljava/lang/String;)Z
    .registers 6

    :try_start_0
    const-string v0, "root"

    invoke-virtual {p1, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_d

    invoke-direct {p0, p2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    const/4 v0, 0x1

    return v0

    :cond_d
    invoke-direct {p0, p2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v0

    invoke-virtual {v0}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v0

    new-instance v1, Ljava/lang/StringBuilder;

    invoke-direct {v1}, Ljava/lang/StringBuilder;-><init>()V

    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v2

    invoke-virtual {v2}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v2

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    sget-object v2, Ljava/io/File;->separator:Ljava/lang/String;

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v1

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v0, v1}, Ljava/lang/String;->startsWith(Ljava/lang/String;)Z

    move-result v0
    :try_end_34
    .catch Ljava/io/IOException; {:try_start_0 .. :try_end_34} :catch_35

    return v0

    :catch_35
    move-exception v0

    const/4 v1, 0x0

    return v1
.end method

.method public onCreate()Z
    .registers 6

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v0

    const/4 v1, 0x0

    invoke-virtual {v0, v1}, Landroid/content/Context;->getExternalFilesDir(Ljava/lang/String;)Ljava/io/File;

    move-result-object v0

    if-eqz v0, :cond_16

    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    const-string v2, "android_data"

    invoke-virtual {v0}, Ljava/io/File;->getParentFile()Ljava/io/File;

    move-result-object v3

    invoke-interface {v1, v2, v3}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;

    :cond_16
    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v1

    invoke-virtual {v1}, Landroid/content/Context;->getObbDir()Ljava/io/File;

    move-result-object v1

    if-eqz v1, :cond_27

    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    const-string v3, "android_obb"

    invoke-interface {v2, v3, v1}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;

    :cond_27
    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v3

    invoke-virtual {v3}, Landroid/content/Context;->getDataDir()Ljava/io/File;

    move-result-object v3

    const-string v4, "data"

    invoke-interface {v2, v4, v3}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;

    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v3

    invoke-virtual {v3}, Landroid/content/Context;->createDeviceProtectedStorageContext()Landroid/content/Context;

    move-result-object v3

    invoke-virtual {v3}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v3

    invoke-virtual {v3}, Ljava/io/File;->getParentFile()Ljava/io/File;

    move-result-object v3

    const-string v4, "user_de_data"

    invoke-interface {v2, v4, v3}, Ljava/util/Map;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;

    const/4 v2, 0x1

    return v2
.end method

.method public openDocument(Ljava/lang/String;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
    .registers 7
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v0

    invoke-virtual {v0}, Ljava/io/File;->isDirectory()Z

    move-result v1

    if-nez v1, :cond_13

    invoke-static {p2}, Landroid/os/ParcelFileDescriptor;->parseMode(Ljava/lang/String;)I

    move-result v1

    invoke-static {v0, v1}, Landroid/os/ParcelFileDescriptor;->open(Ljava/io/File;I)Landroid/os/ParcelFileDescriptor;

    move-result-object v1

    return-object v1

    :cond_13
    new-instance v1, Ljava/io/FileNotFoundException;

    const-string v2, "document is a directory"

    invoke-direct {v1, v2}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v1
.end method

.method public queryChildDocuments(Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
    .registers 12
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    new-instance v0, Landroid/database/MatrixCursor;

    if-eqz p2, :cond_6

    move-object v1, p2

    goto :goto_8

    :cond_6
    sget-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->DOC_COLUMNS:[Ljava/lang/String;

    :goto_8
    invoke-direct {v0, v1}, Landroid/database/MatrixCursor;-><init>([Ljava/lang/String;)V

    const-string v1, "root"

    invoke-virtual {p1, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v1

    if-eqz v1, :cond_40

    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    invoke-interface {v1}, Ljava/util/Map;->entrySet()Ljava/util/Set;

    move-result-object v1

    invoke-interface {v1}, Ljava/util/Set;->iterator()Ljava/util/Iterator;

    move-result-object v1

    :goto_1d
    invoke-interface {v1}, Ljava/util/Iterator;->hasNext()Z

    move-result v2

    if-eqz v2, :cond_3f

    invoke-interface {v1}, Ljava/util/Iterator;->next()Ljava/lang/Object;

    move-result-object v2

    check-cast v2, Ljava/util/Map$Entry;

    invoke-interface {v2}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;

    move-result-object v3

    check-cast v3, Ljava/lang/String;

    invoke-interface {v2}, Ljava/util/Map$Entry;->getKey()Ljava/lang/Object;

    move-result-object v4

    check-cast v4, Ljava/lang/String;

    invoke-interface {v2}, Ljava/util/Map$Entry;->getValue()Ljava/lang/Object;

    move-result-object v5

    check-cast v5, Ljava/io/File;

    invoke-direct {p0, v0, v3, v4, v5}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V

    goto :goto_1d

    :cond_3f
    goto :goto_7b

    :cond_40
    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v1

    invoke-virtual {v1}, Ljava/io/File;->isDirectory()Z

    move-result v2

    if-eqz v2, :cond_ae

    invoke-virtual {v1}, Ljava/io/File;->listFiles()[Ljava/io/File;

    move-result-object v2

    if-eqz v2, :cond_a6

    array-length v3, v2

    const/4 v4, 0x0

    :goto_52
    if-ge v4, v3, :cond_7b

    aget-object v5, v2, v4

    new-instance v6, Ljava/lang/StringBuilder;

    invoke-direct {v6}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v6, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v6

    const-string v7, "/"

    invoke-virtual {v6, v7}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v6

    invoke-virtual {v5}, Ljava/io/File;->getName()Ljava/lang/String;

    move-result-object v7

    invoke-virtual {v6, v7}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v6

    invoke-virtual {v6}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v5}, Ljava/io/File;->getName()Ljava/lang/String;

    move-result-object v7

    invoke-direct {p0, v0, v6, v7, v5}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V

    add-int/lit8 v4, v4, 0x1

    goto :goto_52

    :cond_7b
    :goto_7b
    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v1

    invoke-virtual {v1}, Landroid/content/Context;->getContentResolver()Landroid/content/ContentResolver;

    move-result-object v1

    new-instance v2, Ljava/lang/StringBuilder;

    invoke-direct {v2}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v3

    invoke-virtual {v3}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v3

    invoke-virtual {v2, v3}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v2

    const-string v3, ".documents"

    invoke-virtual {v2, v3}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v2

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v2

    invoke-static {v2, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;

    move-result-object v2

    invoke-virtual {v0, v1, v2}, Landroid/database/MatrixCursor;->setNotificationUri(Landroid/content/ContentResolver;Landroid/net/Uri;)V

    return-object v0

    :cond_a6
    new-instance v3, Ljava/io/FileNotFoundException;

    const-string v4, "directory cannot be listed"

    invoke-direct {v3, v4}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v3

    :cond_ae
    new-instance v2, Ljava/io/FileNotFoundException;

    const-string v3, "not a directory"

    invoke-direct {v2, v3}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v2
.end method

.method public queryDocument(Ljava/lang/String;[Ljava/lang/String;)Landroid/database/Cursor;
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    new-instance v0, Landroid/database/MatrixCursor;

    if-eqz p2, :cond_6

    move-object v1, p2

    goto :goto_8

    :cond_6
    sget-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->DOC_COLUMNS:[Ljava/lang/String;

    :goto_8
    invoke-direct {v0, v1}, Landroid/database/MatrixCursor;-><init>([Ljava/lang/String;)V

    const-string v1, "root"

    invoke-virtual {p1, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v1

    if-eqz v1, :cond_1a

    const-string v1, "efootxi"

    const/4 v2, 0x0

    invoke-direct {p0, v0, p1, v1, v2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V

    goto :goto_2f

    :cond_1a
    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v1

    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;

    invoke-interface {v2, p1}, Ljava/util/Map;->containsKey(Ljava/lang/Object;)Z

    move-result v2

    if-eqz v2, :cond_28

    move-object v2, p1

    goto :goto_2c

    :cond_28
    invoke-virtual {v1}, Ljava/io/File;->getName()Ljava/lang/String;

    move-result-object v2

    :goto_2c
    invoke-direct {p0, v0, p1, v2, v1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V

    :goto_2f
    return-object v0
.end method

.method public queryRoots([Ljava/lang/String;)Landroid/database/Cursor;
    .registers 10

    new-instance v0, Landroid/database/MatrixCursor;

    if-eqz p1, :cond_6

    move-object v1, p1

    goto :goto_8

    :cond_6
    sget-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->ROOT_COLUMNS:[Ljava/lang/String;

    :goto_8
    invoke-direct {v0, v1}, Landroid/database/MatrixCursor;-><init>([Ljava/lang/String;)V

    invoke-virtual {v0}, Landroid/database/MatrixCursor;->newRow()Landroid/database/MatrixCursor$RowBuilder;

    move-result-object v1

    invoke-virtual {v0}, Landroid/database/MatrixCursor;->getColumnNames()[Ljava/lang/String;

    move-result-object v2

    array-length v3, v2

    const/4 v4, 0x0

    :goto_15
    if-ge v4, v3, :cond_86

    aget-object v5, v2, v4

    const-string v6, "root_id"

    invoke-virtual {v6, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_27

    const-string v6, "revival-files"

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_83

    :cond_27
    const-string v6, "document_id"

    invoke-virtual {v6, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_35

    const-string v6, "root"

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_83

    :cond_35
    const-string v6, "title"

    invoke-virtual {v6, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_43

    const-string v6, "efootxi \u8d44\u6e90"

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_83

    :cond_43
    const-string v6, "flags"

    invoke-virtual {v6, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_55

    const/16 v6, 0x10

    invoke-static {v6}, Ljava/lang/Integer;->valueOf(I)Ljava/lang/Integer;

    move-result-object v6

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_83

    :cond_55
    const-string v6, "mime_types"

    invoke-virtual {v6, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_63

    const-string v6, "*/*"

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_83

    :cond_63
    const-string v6, "available_bytes"

    invoke-virtual {v6, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_7f

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;

    move-result-object v6

    invoke-virtual {v6}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v6

    invoke-virtual {v6}, Ljava/io/File;->getFreeSpace()J

    move-result-wide v6

    invoke-static {v6, v7}, Ljava/lang/Long;->valueOf(J)Ljava/lang/Long;

    move-result-object v6

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    goto :goto_83

    :cond_7f
    const/4 v6, 0x0

    invoke-virtual {v1, v6}, Landroid/database/MatrixCursor$RowBuilder;->add(Ljava/lang/Object;)Landroid/database/MatrixCursor$RowBuilder;

    :goto_83
    add-int/lit8 v4, v4, 0x1

    goto :goto_15

    :cond_86
    return-object v0
.end method

.method public renameDocument(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
    .registers 10
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    invoke-direct {p0, p2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->validateName(Ljava/lang/String;)V

    const/16 v0, 0x2f

    invoke-virtual {p1, v0}, Ljava/lang/String;->lastIndexOf(I)I

    move-result v0

    if-ltz v0, :cond_47

    const/4 v1, 0x0

    invoke-virtual {p1, v1, v0}, Ljava/lang/String;->substring(II)Ljava/lang/String;

    move-result-object v1

    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;

    move-result-object v2

    new-instance v3, Ljava/lang/StringBuilder;

    invoke-direct {v3}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v3

    const-string v4, "/"

    invoke-virtual {v3, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v3

    invoke-virtual {v3, p2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v3

    invoke-virtual {v3}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v3

    invoke-direct {p0, v3}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->resolve(Ljava/lang/String;)Ljava/io/File;

    move-result-object v4

    invoke-virtual {v4}, Ljava/io/File;->exists()Z

    move-result v5

    if-nez v5, :cond_3f

    invoke-virtual {v2, v4}, Ljava/io/File;->renameTo(Ljava/io/File;)Z

    move-result v5

    if-eqz v5, :cond_3f

    invoke-direct {p0, v1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->notifyChildren(Ljava/lang/String;)V

    return-object v3

    :cond_3f
    new-instance v5, Ljava/io/FileNotFoundException;

    const-string v6, "rename failed"

    invoke-direct {v5, v6}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v5

    :cond_47
    new-instance v1, Ljava/io/FileNotFoundException;

    const-string v2, "root cannot be renamed"

    invoke-direct {v1, v2}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw v1
.end method
```

## org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali

**DEX file:** classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali
```smali
.class public final Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;
.super Landroid/content/ContentProvider;
.source "EfootxiUpdateProvider.java"


# direct methods
.method public constructor <init>()V
    .registers 1

    .line 17
    invoke-direct {p0}, Landroid/content/ContentProvider;-><init>()V

    return-void
.end method

.method private fileFor(Landroid/net/Uri;)Ljava/io/File;
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    .line 75
    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->validateUri(Landroid/net/Uri;)V

    .line 77
    :try_start_3
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->getContext()Landroid/content/Context;

    move-result-object p1

    invoke-static {p1}, Lorg/efootballrevival/bootstrap/ApkUpdater;->updateFile(Landroid/content/Context;)Ljava/io/File;

    move-result-object p1

    .line 78
    invoke-virtual {p1}, Ljava/io/File;->isFile()Z

    move-result v0

    if-eqz v0, :cond_12

    return-object p1

    :cond_12
    new-instance p1, Ljava/io/FileNotFoundException;

    const-string v0, "\u66f4\u65b0\u6587\u4ef6\u4e0d\u5b58\u5728"

    invoke-direct {p1, v0}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    throw p1
    :try_end_1a
    .catch Ljava/io/IOException; {:try_start_3 .. :try_end_1a} :catch_1a

    :catch_1a
    move-exception p1

    .line 81
    new-instance v0, Ljava/io/FileNotFoundException;

    const-string v1, "\u65e0\u6cd5\u8bfb\u53d6\u66f4\u65b0\u6587\u4ef6"

    invoke-direct {v0, v1}, Ljava/io/FileNotFoundException;-><init>(Ljava/lang/String;)V

    .line 82
    invoke-virtual {v0, p1}, Ljava/io/FileNotFoundException;->initCause(Ljava/lang/Throwable;)Ljava/lang/Throwable;

    .line 83
    throw v0
.end method

.method private validateUri(Landroid/net/Uri;)V
    .registers 4

    if-eqz p1, :cond_4a

    .line 67
    const-string v0, "content"

    invoke-virtual {p1}, Landroid/net/Uri;->getScheme()Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v0, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_4a

    new-instance v0, Ljava/lang/StringBuilder;

    invoke-direct {v0}, Ljava/lang/StringBuilder;-><init>()V

    .line 68
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->getContext()Landroid/content/Context;

    move-result-object v1

    invoke-virtual {v1}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v0, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, ".efootxi.update"

    invoke-virtual {v0, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v0}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v0

    invoke-virtual {p1}, Landroid/net/Uri;->getAuthority()Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v0, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_4a

    const-string v0, "/update.apk"

    .line 69
    invoke-virtual {p1}, Landroid/net/Uri;->getEncodedPath()Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v0, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_4a

    .line 70
    invoke-virtual {p1}, Landroid/net/Uri;->getQuery()Ljava/lang/String;

    move-result-object v0

    if-nez v0, :cond_4a

    invoke-virtual {p1}, Landroid/net/Uri;->getFragment()Ljava/lang/String;

    move-result-object p1

    if-nez p1, :cond_4a

    return-void

    .line 71
    :cond_4a
    new-instance p1, Ljava/lang/SecurityException;

    const-string v0, "\u65e0\u6743\u8bfb\u53d6\u6b64\u6587\u4ef6"

    invoke-direct {p1, v0}, Ljava/lang/SecurityException;-><init>(Ljava/lang/String;)V

    throw p1
.end method


# virtual methods
.method public attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
    .registers 5

    .line 19
    iget-boolean v0, p2, Landroid/content/pm/ProviderInfo;->exported:Z

    if-nez v0, :cond_29

    iget-boolean v0, p2, Landroid/content/pm/ProviderInfo;->grantUriPermissions:Z

    if-eqz v0, :cond_29

    new-instance v0, Ljava/lang/StringBuilder;

    invoke-direct {v0}, Ljava/lang/StringBuilder;-><init>()V

    .line 20
    invoke-virtual {p1}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v0, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, ".efootxi.update"

    invoke-virtual {v0, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v0}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v0

    iget-object v1, p2, Landroid/content/pm/ProviderInfo;->authority:Ljava/lang/String;

    invoke-virtual {v0, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_29

    .line 22
    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V

    return-void

    .line 21
    :cond_29
    new-instance p1, Ljava/lang/SecurityException;

    const-string p2, "\u66f4\u65b0\u6587\u4ef6\u63d0\u4f9b\u7a0b\u5e8f\u914d\u7f6e\u65e0\u6548"

    invoke-direct {p1, p2}, Ljava/lang/SecurityException;-><init>(Ljava/lang/String;)V

    throw p1
.end method

.method public delete(Landroid/net/Uri;Ljava/lang/String;[Ljava/lang/String;)I
    .registers 4

    .line 63
    new-instance p1, Ljava/lang/UnsupportedOperationException;

    const-string p2, "\u66f4\u65b0\u6587\u4ef6\u53ea\u5141\u8bb8\u8bfb\u53d6"

    invoke-direct {p1, p2}, Ljava/lang/UnsupportedOperationException;-><init>(Ljava/lang/String;)V

    throw p1
.end method

.method public getType(Landroid/net/Uri;)Ljava/lang/String;
    .registers 2

    .line 28
    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->validateUri(Landroid/net/Uri;)V

    .line 29
    const-string p1, "application/vnd.android.package-archive"

    return-object p1
.end method

.method public insert(Landroid/net/Uri;Landroid/content/ContentValues;)Landroid/net/Uri;
    .registers 3

    .line 55
    new-instance p1, Ljava/lang/UnsupportedOperationException;

    const-string p2, "\u66f4\u65b0\u6587\u4ef6\u53ea\u5141\u8bb8\u8bfb\u53d6"

    invoke-direct {p1, p2}, Ljava/lang/UnsupportedOperationException;-><init>(Ljava/lang/String;)V

    throw p1
.end method

.method public onCreate()Z
    .registers 2

    const/4 v0, 0x1

    return v0
.end method

.method public openFile(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/FileNotFoundException;
        }
    .end annotation

    .line 50
    const-string v0, "r"

    invoke-virtual {v0, p2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result p2

    if-eqz p2, :cond_13

    .line 51
    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->fileFor(Landroid/net/Uri;)Ljava/io/File;

    move-result-object p1

    const/high16 p2, 0x10000000

    invoke-static {p1, p2}, Landroid/os/ParcelFileDescriptor;->open(Ljava/io/File;I)Landroid/os/ParcelFileDescriptor;

    move-result-object p1

    return-object p1

    .line 50
    :cond_13
    new-instance p1, Ljava/lang/SecurityException;

    const-string p2, "\u66f4\u65b0\u6587\u4ef6\u53ea\u5141\u8bb8\u8bfb\u53d6"

    invoke-direct {p1, p2}, Ljava/lang/SecurityException;-><init>(Ljava/lang/String;)V

    throw p1
.end method

.method public query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
    .registers 10

    .line 35
    :try_start_0
    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->fileFor(Landroid/net/Uri;)Ljava/io/File;

    move-result-object p1
    :try_end_4
    .catch Ljava/io/FileNotFoundException; {:try_start_0 .. :try_end_4} :catch_44

    .line 37
    const-string p3, "_size"

    const-string p4, "_display_name"

    const/4 p5, 0x0

    const/4 v0, 0x1

    if-nez p2, :cond_13

    const/4 p2, 0x2

    .line 38
    new-array p2, p2, [Ljava/lang/String;

    aput-object p4, p2, p5

    aput-object p3, p2, v0

    .line 39
    :cond_13
    array-length v1, p2

    new-array v1, v1, [Ljava/lang/Object;

    .line 40
    :goto_16
    array-length v2, p2

    if-ge p5, v2, :cond_3b

    .line 41
    aget-object v2, p2, p5

    invoke-virtual {p4, v2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v2

    if-eqz v2, :cond_26

    const-string v2, "efootxi.apk"

    aput-object v2, v1, p5

    goto :goto_38

    .line 42
    :cond_26
    aget-object v2, p2, p5

    invoke-virtual {p3, v2}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v2

    if-eqz v2, :cond_38

    invoke-virtual {p1}, Ljava/io/File;->length()J

    move-result-wide v2

    invoke-static {v2, v3}, Ljava/lang/Long;->valueOf(J)Ljava/lang/Long;

    move-result-object v2

    aput-object v2, v1, p5

    :cond_38
    :goto_38
    add-int/lit8 p5, p5, 0x1

    goto :goto_16

    .line 44
    :cond_3b
    new-instance p1, Landroid/database/MatrixCursor;

    invoke-direct {p1, p2, v0}, Landroid/database/MatrixCursor;-><init>([Ljava/lang/String;I)V

    .line 45
    invoke-virtual {p1, v1}, Landroid/database/MatrixCursor;->addRow([Ljava/lang/Object;)V

    return-object p1

    :catch_44
    move-exception p1

    .line 36
    new-instance p2, Ljava/lang/IllegalArgumentException;

    invoke-virtual {p1}, Ljava/io/FileNotFoundException;->getMessage()Ljava/lang/String;

    move-result-object p3

    invoke-direct {p2, p3, p1}, Ljava/lang/IllegalArgumentException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw p2
.end method

.method public update(Landroid/net/Uri;Landroid/content/ContentValues;Ljava/lang/String;[Ljava/lang/String;)I
    .registers 5

    .line 59
    new-instance p1, Ljava/lang/UnsupportedOperationException;

    const-string p2, "\u66f4\u65b0\u6587\u4ef6\u53ea\u5141\u8bb8\u8bfb\u53d6"

    invoke-direct {p1, p2}, Ljava/lang/UnsupportedOperationException;-><init>(Ljava/lang/String;)V

    throw p1
.end method
```

## DEX-wide cross-reference scan

### GatewayBootActivity
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/ResourceBootstrap.smali:263:    const-string v2, "org.efootballrevival.runtimeprobe.GatewayBootActivity"
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:1:.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:10:.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:16:.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;Ljava/lang/Throwable;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:21:    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:23:    iput-object p2, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$1:Ljava/lang/Throwable;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:33:    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:35:    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;->f$1:Ljava/lang/Throwable;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3.smali:37:    invoke-virtual {v0, v1}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$2$org-efootballrevival-runtimeprobe-GatewayBootActivity(Ljava/lang/Throwable;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:1:.class public final Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:3:.source "GatewayBootActivity.java"
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:17:.method synthetic lambda$onCreate$0$org-efootballrevival-runtimeprobe-GatewayBootActivity()V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:25:.method synthetic lambda$onCreate$1$org-efootballrevival-runtimeprobe-GatewayBootActivity(Landroid/content/DialogInterface;I)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:28:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->finish()V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:33:.method synthetic lambda$onCreate$2$org-efootballrevival-runtimeprobe-GatewayBootActivity(Ljava/lang/Throwable;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:41:.method synthetic lambda$onCreate$3$org-efootballrevival-runtimeprobe-GatewayBootActivity()V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:53:    new-instance v0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:55:    invoke-direct {v0, p0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;-><init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:57:    invoke-virtual {p0, v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->runOnUiThread(Ljava/lang/Runnable;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:72:    new-instance v1, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:74:    invoke-direct {v1, p0, v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda3;-><init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;Ljava/lang/Throwable;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:76:    invoke-virtual {p0, v1}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->runOnUiThread(Ljava/lang/Runnable;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:108:    invoke-virtual {p0, v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->setContentView(Landroid/view/View;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:112:    new-instance v2, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity.smali:114:    invoke-direct {v2, p0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;-><init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali:1:.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali:10:.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali:14:.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali:19:    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali:29:    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda0.smali:31:    invoke-virtual {v0, p1, p2}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$1$org-efootballrevival-runtimeprobe-GatewayBootActivity(Landroid/content/DialogInterface;I)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali:1:.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali:10:.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali:14:.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali:19:    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali:29:    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda2.smali:31:    invoke-virtual {v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$0$org-efootballrevival-runtimeprobe-GatewayBootActivity()V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali:1:.class public final synthetic Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali:10:.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali:14:.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali:19:    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali:29:    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1;->f$0:Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/GatewayBootActivity$$ExternalSyntheticLambda1.smali:31:    invoke-virtual {v0}, Lorg/efootballrevival/runtimeprobe/GatewayBootActivity;->lambda$onCreate$3$org-efootballrevival-runtimeprobe-GatewayBootActivity()V

### EmbeddedGatewayService
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali:1:.class public final Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali:3:.source "EmbeddedGatewayService.java"
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali:21:.method synthetic lambda$onCreate$0$org-efootballrevival-runtimeprobe-EmbeddedGatewayService()V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali:25:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;->getApplicationContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali:63:    new-instance v1, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali:65:    invoke-direct {v1, p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;-><init>(Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali:1:.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali:10:.field public final synthetic f$0:Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali:14:.method public synthetic constructor <init>(Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali:19:    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali:29:    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0;->f$0:Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali:31:    invoke-virtual {v0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;->lambda$onCreate$0$org-efootballrevival-runtimeprobe-EmbeddedGatewayService()V
output/step09/original-smali/classes4/com/efootball/revival/BootActivity.smali:197:    const-class v0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayService;

### ResourceDocumentsProvider
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1:.class public final Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:3:.source "ResourceDocumentsProvider.java"
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:69:    sput-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->ROOT_COLUMNS:[Ljava/lang/String;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:93:    sput-object v0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->DOC_COLUMNS:[Ljava/lang/String;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:107:    iput-object v0, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:327:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->resolve(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:368:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:380:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:460:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:471:    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:655:    invoke-direct {p0, p3}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->validateName(Ljava/lang/String;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:657:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:689:    invoke-direct {p0, v1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->resolve(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:742:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->notifyChildren(Ljava/lang/String;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:796:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:816:    invoke-direct {p0, v0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->notifyChildren(Ljava/lang/String;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:842:    invoke-direct {p0, p2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:849:    invoke-direct {p0, p2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:861:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:902:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:914:    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:925:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:935:    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:942:    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:944:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:956:    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:958:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:991:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1038:    sget-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->DOC_COLUMNS:[Ljava/lang/String;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1051:    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1092:    invoke-direct {p0, v0, v3, v4, v5}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1100:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1155:    invoke-direct {p0, v0, v6, v7, v5}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1163:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1175:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1241:    sget-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->DOC_COLUMNS:[Ljava/lang/String;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1258:    invoke-direct {p0, v0, p1, v1, v2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1263:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1267:    iget-object v2, p0, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->roots:Ljava/util/Map;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1285:    invoke-direct {p0, v0, p1, v2, v1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->add(Landroid/database/MatrixCursor;Ljava/lang/String;Ljava/lang/String;Ljava/io/File;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1303:    sget-object v1, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->ROOT_COLUMNS:[Ljava/lang/String;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1412:    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1454:    invoke-direct {p0, p2}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->validateName(Ljava/lang/String;)V
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1470:    invoke-direct {p0, p1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->existing(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1496:    invoke-direct {p0, v3}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->resolve(Ljava/lang/String;)Ljava/io/File;
output/step09/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1512:    invoke-direct {p0, v1}, Lorg/efootballrevival/runtimeprobe/ResourceDocumentsProvider;->notifyChildren(Ljava/lang/String;)V

### EfootxiUpdateProvider
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:1:.class public final Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:3:.source "EfootxiUpdateProvider.java"
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:25:    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->validateUri(Landroid/net/Uri;)V
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:29:    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:97:    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->getContext()Landroid/content/Context;
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:238:    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->validateUri(Landroid/net/Uri;)V
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:285:    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->fileFor(Landroid/net/Uri;)Ljava/io/File;
output/step09/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:313:    invoke-direct {p0, p1}, Lorg/efootballrevival/bootstrap/EfootxiUpdateProvider;->fileFor(Landroid/net/Uri;)Ljava/io/File;

### com.efootxi.game.documents

### com.efootxi.game.efootxi.update

### content://com.efootxi.game

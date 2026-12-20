# Step 10 — DEX-wide URI caller scan and dependency implementation extraction

- Original APK SHA-256: 237dcd34ededfcd1da4bf852ff5de41a238e595fdfe99f12b238b5260af178b8
- Source release: efootxi-reference-v2.1
- Disassembler: pinned baksmali 3.0.10
- DEX files extracted: 8

## A. DEX-wide URI/provider/API call-site scan

### Pattern: DocumentsContract
- Matching lines: 122
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:62:    invoke-static {p0, p1, p2, p3}, Landroid/provider/DocumentsContract;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:86:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->canRead(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:101:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->canWrite(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:181:    invoke-static {v0, v1}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:203:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->exists(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:218:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getName(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:233:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:257:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->isDirectory(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:272:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->isFile(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:287:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->isVirtual(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:302:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->lastModified(Landroid/content/Context;Landroid/net/Uri;)J
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:317:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->length(Landroid/content/Context;Landroid/net/Uri;)J
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:338:    invoke-static {v0}, Landroid/provider/DocumentsContract;->getDocumentId(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:343:    invoke-static {v0, v2}, Landroid/provider/DocumentsContract;->buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:392:    invoke-static {v1, v0}, Landroid/provider/DocumentsContract;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:514:    invoke-static {v1, v2, p1}, Landroid/provider/DocumentsContract;->renameDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:38:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->canRead(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:53:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->canWrite(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:95:    invoke-static {v0, v1}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:117:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->exists(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:132:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getName(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:147:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:171:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->isDirectory(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:186:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->isFile(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:201:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->isVirtual(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:216:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->lastModified(Landroid/content/Context;Landroid/net/Uri;)J
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:231:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->length(Landroid/content/Context;Landroid/net/Uri;)J
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:1:.class Landroidx/documentfile/provider/DocumentsContractApi19;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:3:.source "DocumentsContractApi19.java"
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:40:    invoke-static {p0, p1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getRawType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:74:    invoke-static {p0, p1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getRawType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:81:    invoke-static {p0, p1, v3, v2}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForInt(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;I)I
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:215:    invoke-static {v9}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:252:    invoke-static {v9}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:257:    invoke-static {v9}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:270:    invoke-static {p0, p1, v0, v1, v2}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForLong(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;J)J
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:285:    invoke-static {p0, p1, v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForString(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:300:    invoke-static {p0, p1, v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForString(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:311:    invoke-static {p0, p1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getRawType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:336:    invoke-static {p0, p1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getRawType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:351:    invoke-static {p0, p1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getRawType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:388:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->isDocumentUri(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:400:    invoke-static {p0, p1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getFlags(Landroid/content/Context;Landroid/net/Uri;)J
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:430:    invoke-static {p0, p1, v0, v1, v2}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForLong(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;J)J
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:445:    invoke-static {p0, p1, v0, v1, v2}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForLong(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;J)J
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:458:    invoke-static {p0, p1, p2, v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->queryForLong(Landroid/content/Context;Landroid/net/Uri;Ljava/lang/String;J)J
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:523:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:528:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:565:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:570:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:631:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:636:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:673:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:678:    invoke-static {v8}, Landroidx/documentfile/provider/DocumentsContractApi19;->closeQuietly(Ljava/lang/AutoCloseable;)V
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentFile.smali:60:    invoke-static {p1}, Landroid/provider/DocumentsContract;->getTreeDocumentId(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentFile.smali:65:    invoke-static {p1, v1}, Landroid/provider/DocumentsContract;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentFile.smali:80:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->isDocumentUri(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl.smali:1:.class Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl.smali:3:.source "DocumentsContractCompat.java"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl.smali:8:    value = Landroidx/core/provider/DocumentsContractCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl.smali:13:    name = "DocumentsContractApi24Impl"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl.smali:31:    invoke-static {p0}, Landroid/provider/DocumentsContract;->isTreeUri(Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl.smali:47:    invoke-static {p0, p1, p2}, Landroid/provider/DocumentsContract;->removeDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:1:.class Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:3:.source "DocumentsContractCompat.java"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:8:    value = Landroidx/core/provider/DocumentsContractCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:13:    name = "DocumentsContractApi19Impl"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:31:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:47:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:58:    invoke-static {p0}, Landroid/provider/DocumentsContract;->getDocumentId(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:69:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->isDocumentUri(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentCompat.smali:1:.class public final Landroidx/core/provider/DocumentsContractCompat$DocumentCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentCompat.smali:3:.source "DocumentsContractCompat.java"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentCompat.smali:8:    value = Landroidx/core/provider/DocumentsContractCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:1:.class Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:3:.source "DocumentsContractCompat.java"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:8:    value = Landroidx/core/provider/DocumentsContractCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:13:    name = "DocumentsContractApi21Impl"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:31:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:42:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:53:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:64:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildTreeDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:80:    invoke-static {p0, p1, p2, p3}, Landroid/provider/DocumentsContract;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:91:    invoke-static {p0}, Landroid/provider/DocumentsContract;->getTreeDocumentId(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:107:    invoke-static {p0, p1, p2}, Landroid/provider/DocumentsContract;->renameDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:1:.class public final Landroidx/core/provider/DocumentsContractCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:3:.source "DocumentsContractCompat.java"
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:9:        Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl;,
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:10:        Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;,
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:11:        Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl;,
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:12:        Landroidx/core/provider/DocumentsContractCompat$DocumentCompat;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:35:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:46:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:57:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:68:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:79:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildTreeDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:95:    invoke-static {p0, p1, p2, p3}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:106:    invoke-static {p0}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl;->getDocumentId(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:117:    invoke-static {p0}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->getTreeDocumentId(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:128:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl;->isDocumentUri(Landroid/content/Context;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:139:    invoke-static {p0}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl;->isTreeUri(Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:155:    invoke-static {p0, p1, p2}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi24Impl;->removeDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Landroid/net/Uri;)Z
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:171:    invoke-static {p0, p1, p2}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->renameDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:59:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:237:    invoke-static {v8, v6}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:356:    invoke-static {v8, v14}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:378:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:392:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:404:    invoke-static {v7, v14, v13, v15}, Landroid/provider/DocumentsContract;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:429:    invoke-static {v7, v5, v13, v2}, Landroid/provider/DocumentsContract;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:563:    invoke-static {v7, v10, v1, v0}, Landroid/provider/DocumentsContract;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:735:    invoke-static {v7, v10, v13, v0}, Landroid/provider/DocumentsContract;->createDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:773:    invoke-static {v7, v1, v3}, Landroid/provider/DocumentsContract;->renameDocument(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:797:    invoke-static {v7, v0}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:802:    invoke-static {v7, v10}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:807:    invoke-static {v7, v5}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:829:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:1078:    invoke-static {v7, v0}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:1083:    invoke-static {v7, v1}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:1086:    invoke-static {v7, v5}, Landroid/provider/DocumentsContract;->deleteDocument(Landroid/content/ContentResolver;Landroid/net/Uri;)Z
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:402:    invoke-static {v1, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1197:    invoke-static {v2, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;

### Pattern: ContentResolver;->
- Matching lines: 55
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzpl.smali:72:    invoke-virtual {v0, v1, v2, p0}, Landroid/content/ContentResolver;->registerContentObserver(Landroid/net/Uri;ZLandroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzpl.smali:83:    invoke-virtual {v0, p0}, Landroid/content/ContentResolver;->unregisterContentObserver(Landroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfnm.smali:154:    invoke-virtual {v0, v1, v2, p0}, Landroid/content/ContentResolver;->registerContentObserver(Landroid/net/Uri;ZLandroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfnm.smali:169:    invoke-virtual {v0, p0}, Landroid/content/ContentResolver;->unregisterContentObserver(Landroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzgs.smali:190:    invoke-virtual {v7, v5, v8, v6}, Landroid/content/ContentResolver;->openTypedAssetFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/Bundle;)Landroid/content/res/AssetFileDescriptor;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzgs.smali:203:    invoke-virtual {v6, v5, v7}, Landroid/content/ContentResolver;->openAssetFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/content/res/AssetFileDescriptor;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgn.smali:48:    invoke-virtual/range {v0 .. v5}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgn.smali:167:    invoke-virtual/range {v0 .. v5}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgt.smali:137:    invoke-virtual {p1, p2, p3, v0}, Landroid/content/ContentResolver;->registerContentObserver(Landroid/net/Uri;ZLandroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgt.smali:239:    invoke-virtual {v3, v2}, Landroid/content/ContentResolver;->unregisterContentObserver(Landroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgt.smali:438:    invoke-virtual/range {v0 .. v5}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgi.smali:219:    invoke-virtual {p1, p3, v1, v0}, Landroid/content/ContentResolver;->registerContentObserver(Landroid/net/Uri;ZLandroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzhb.smali:71:    invoke-virtual {p1, v1, v2, v0}, Landroid/content/ContentResolver;->registerContentObserver(Landroid/net/Uri;ZLandroid/database/ContentObserver;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzhb.smali:164:    invoke-virtual {v1, v2}, Landroid/content/ContentResolver;->unregisterContentObserver(Landroid/database/ContentObserver;)V
output/step10/original-smali/classes/com/adjust/sdk/InstallReferrerHuawei.smali:179:    invoke-virtual/range {v3 .. v8}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/com/adjust/sdk/DeviceInfo.smali:637:    invoke-virtual/range {v5 .. v10}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/com/adjust/sdk/PreinstallUtil.smali:879:    invoke-virtual/range {v2 .. v7}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2502:    invoke-virtual {p0, v8}, Landroid/content/ContentResolver;->acquireUnstableContentProviderClient(Landroid/net/Uri;)Landroid/content/ContentProviderClient;
output/step10/original-smali/classes/com/google/android/gms/auth/GoogleAuthUtil.smali:338:    invoke-static {p5}, Landroid/content/ContentResolver;->validateSyncExtrasBundle(Landroid/os/Bundle;)V
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:100:    invoke-virtual {p0, v4}, Landroid/content/ContentResolver;->acquireUnstableContentProviderClient(Landroid/net/Uri;)Landroid/content/ContentProviderClient;
output/step10/original-smali/classes/androidx/emoji2/text/FontRequestEmojiCompatConfig$FontProviderHelper.smali:83:    invoke-virtual {p1, p2, v0, p3}, Landroid/content/ContentResolver;->registerContentObserver(Landroid/net/Uri;ZLandroid/database/ContentObserver;)V
output/step10/original-smali/classes/androidx/emoji2/text/FontRequestEmojiCompatConfig$FontProviderHelper.smali:96:    invoke-virtual {p1, p2}, Landroid/content/ContentResolver;->unregisterContentObserver(Landroid/database/ContentObserver;)V
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:372:    invoke-virtual/range {v1 .. v6}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:194:    invoke-virtual/range {v2 .. v7}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:497:    invoke-virtual/range {v2 .. v7}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:605:    invoke-virtual/range {v2 .. v7}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/print/PrintHelper.smali:373:    invoke-virtual {v2, p1}, Landroid/content/ContentResolver;->openInputStream(Landroid/net/Uri;)Ljava/io/InputStream;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:542:    invoke-virtual {v3, p1}, Landroid/content/ContentResolver;->openInputStream(Landroid/net/Uri;)Ljava/io/InputStream;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1843:    invoke-virtual/range {v3 .. v8}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider$1.smali:57:    invoke-virtual {v0, v1, v2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/content/ContentResolverCompat$Api16Impl.smali:31:    invoke-virtual/range {p0 .. p6}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/core/provider/FontProvider$Api16Impl.smali:33:    invoke-virtual/range {p0 .. p6}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/database/Cursor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatUtil$Api19Impl.smali:36:    invoke-virtual {p0, p1, p2, p3}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatApi21Impl.smali:525:    invoke-virtual {p4, p3, v0, p2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatApi29Impl.smali:323:    invoke-virtual {p1, v5, v6, p2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat.smali:1913:    invoke-virtual {p1, v0}, Landroid/content/ContentResolver;->openInputStream(Landroid/net/Uri;)Ljava/io/InputStream;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatBaseImpl.smali:421:    invoke-virtual {p3, p2}, Landroid/content/ContentResolver;->openInputStream(Landroid/net/Uri;)Ljava/io/InputStream;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatApi26Impl.smali:609:    invoke-virtual {p1, p4, v0, p2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:1470:    invoke-virtual/range {v2 .. v7}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:1602:    invoke-virtual {v2, v1}, Landroid/content/ContentResolver;->openInputStream(Landroid/net/Uri;)Ljava/io/InputStream;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:2376:    invoke-virtual/range {v2 .. v7}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:2485:    invoke-virtual {v2, v3, v1}, Landroid/content/ContentResolver;->insert(Landroid/net/Uri;Landroid/content/ContentValues;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:2544:    invoke-virtual {v2, v5, v1}, Landroid/content/ContentResolver;->openOutputStream(Landroid/net/Uri;Ljava/lang/String;)Ljava/io/OutputStream;
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:146:    invoke-virtual {v0, p0}, Landroid/content/ContentResolver;->openInputStream(Landroid/net/Uri;)Ljava/io/InputStream;
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:235:    invoke-virtual {v0, v2}, Landroid/content/ContentResolver;->openOutputStream(Landroid/net/Uri;)Ljava/io/OutputStream;
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:341:    invoke-virtual {v0, p0}, Landroid/content/ContentResolver;->openOutputStream(Landroid/net/Uri;)Ljava/io/OutputStream;
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:523:    invoke-virtual {p0, p2, v0}, Landroid/content/ContentResolver;->takePersistableUriPermission(Landroid/net/Uri;I)V
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:567:    invoke-virtual {v0}, Landroid/content/ContentResolver;->getPersistedUriPermissions()Ljava/util/List;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:73:    invoke-virtual/range {v1 .. v6}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:255:    invoke-virtual/range {v1 .. v6}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:479:    invoke-virtual/range {v1 .. v6}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:594:    invoke-virtual {v7, v1, v3}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:648:    invoke-virtual {v7, v1, v3}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:1134:    invoke-virtual/range {v0 .. v5}, Landroid/content/ContentResolver;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:408:    invoke-virtual {v0, v1, v2}, Landroid/content/ContentResolver;->notifyChange(Landroid/net/Uri;Landroid/database/ContentObserver;)V

### Pattern: ContentProviderClient;->
- Matching lines: 7
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2531:    invoke-virtual/range {v7 .. v12}, Landroid/content/ContentProviderClient;->query(Landroid/net/Uri;[Ljava/lang/String;Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2543:    invoke-virtual {v7}, Landroid/content/ContentProviderClient;->release()Z
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2706:    invoke-virtual {v7}, Landroid/content/ContentProviderClient;->release()Z
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2745:    invoke-virtual {v7}, Landroid/content/ContentProviderClient;->release()Z
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:114:    invoke-virtual {p0, v4, v3, v2}, Landroid/content/ContentProviderClient;->call(Ljava/lang/String;Ljava/lang/String;Landroid/os/Bundle;)Landroid/os/Bundle;
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:122:    invoke-virtual {p0}, Landroid/content/ContentProviderClient;->release()Z
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:129:    invoke-virtual {p0}, Landroid/content/ContentProviderClient;->release()Z

### Pattern: Uri;->parse
- Matching lines: 137
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzhjn.smali:33:    invoke-static {v3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbme.smali:109:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzhw.smali:57:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbkx.smali:242:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbkx.smali:618:    invoke-static {v8}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcfj.smali:1222:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbtg.smali:152:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzdob.smali:388:    invoke-static {v3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzhj.smali:1261:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcgu.smali:1054:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcgu.smali:1322:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcgu.smali:2887:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcgu.smali:2910:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzccr.smali:2222:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzccr.smali:2249:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbxh.smali:413:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzceh.smali:543:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbtp.smali:117:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfmp.smali:513:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfmp.smali:527:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbew.smali:52:    invoke-static {v4}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzchq.smali:224:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:140:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:695:    invoke-static/range {p1 .. p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1299:    invoke-static/range {p1 .. p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1584:    invoke-static {v5}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcgc.smali:553:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcfm.smali:840:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbee.smali:172:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzawo.smali:200:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzawo.smali:259:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzawo.smali:343:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcfh.smali:928:    invoke-static {v6}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcfh.smali:1512:    invoke-static {v3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzewy.smali:36:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzewy.smali:325:    invoke-static/range {v20 .. v20}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbtr.smali:282:    invoke-static {v4}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbtr.smali:308:    invoke-static {v4}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzchj.smali:1788:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcef.smali:342:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcef.smali:403:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzdnr.smali:57:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzehy.smali:74:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcfe.smali:405:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbjv.smali:137:    invoke-static {v8}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzefo.smali:990:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzede.smali:181:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbjt.smali:82:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbjt.smali:149:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzdvo.smali:560:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbfa.smali:155:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcaf.smali:72:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcaf.smali:80:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpw.smali:258:    invoke-static {v3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbtn.smali:60:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzaqq.smali:92:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfgm.smali:142:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfgm.smali:203:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfgm.smali:299:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/consent_sdk/zzca.smali:78:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/consent_sdk/zzca.smali:594:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzhf.smali:71:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgh.smali:23:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgh.smali:33:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznw.smali:7153:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzkm.smali:245:    invoke-static {v5}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzkm.smali:679:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzt.smali:278:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzja.smali:6057:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzgx.smali:177:    invoke-static {v5}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:48:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/play/core/assetpacks/bz.smali:235:    invoke-static {v3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/play/core/assetpacks/ep.smali:233:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/FeedbackContact.smali:31:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1083:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/ActivityHandler.smali:3605:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/InstallReferrerHuawei.smali:148:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/AdjustLinkResolution.smali:145:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/DeviceInfo.smali:623:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/PreinstallUtil.smali:857:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/AttributionHandler.smali:290:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity.smali:12002:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/games/zzq.smali:107:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/games/zzq.smali:118:    invoke-static {v4}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/games/internal/game/zzb.smali:86:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/games/zze.smali:103:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/games/zze.smali:123:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/games/zze.smali:141:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/identifier/zza.smali:32:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/util/logging/csi/CsiUrlBuilder.smali:48:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/signalgeneration/TaggingLibraryJsInterface.smali:888:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/signalgeneration/zzab.smali:1694:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:193:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzaw.smali:39:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:161:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:229:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:696:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/overlay/zza.smali:166:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/overlay/zza.smali:179:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/auth/api/signin/GoogleSignInAccount.smali:275:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/auth/api/credentials/Credential.smali:153:    invoke-static {p6}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/common/data/DataBufferRef.smali:346:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/common/GoogleApiAvailabilityLight.smali:261:    invoke-static {p3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/common/images/WebImage.smali:143:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/appcompat/widget/SearchView.smali:909:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:806:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/webkit/URLUtilCompat.smali:342:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/webkit/WebViewCompat.smali:28:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/webkit/WebViewCompat.smali:37:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/work/impl/model/WorkTypeConverters.smali:219:    invoke-static {v6}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/work/impl/foreground/SystemForegroundDispatcher.smali:333:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserActionsIntent.smali:108:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserActionsIntent.smali:242:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/browser/customtabs/CustomTabsClient.smali:232:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/cursoradapter/widget/SimpleCursorAdapter.smali:393:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/app/RemoteInput.smali:617:    invoke-static {v3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/net/UriKt.smali:146:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat.smali:1822:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/android/support/v4/media/MediaMetadataCompat.smali:707:    invoke-static {v4}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/android/support/v4/media/MediaMetadataCompat.smali:737:    invoke-static {v4}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/com/google/firebase/messaging/NotificationParams.smali:659:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/com/google/firebase/messaging/CommonNotificationBuilder.smali:1216:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/com/google/firebase/messaging/RemoteMessage$Notification.smali:462:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/gadsme/support/Native.smali:98:    invoke-static {p0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/gadsme/support/video/ExoPlayerAdapter.smali:360:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/applilink/sdk/analysis/AnalysisNetworkCore$3.smali:98:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/applilink/sdk/common/adview/ApplilinkAdViewVideo.smali:3931:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkWebViewClient.smali:2514:    invoke-static {v2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/ExpansionDownloader/DownloaderOTA.smali:262:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/ExpansionDownloader/DownloaderOTA.smali:283:    invoke-static {p3}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/ExpansionDownloader/DownloaderManager.smali:472:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/ExpansionDownloader/DownloaderManager.smali:491:    invoke-static {v1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/android/common/KWebDialog$MyWebViewClient.smali:131:    invoke-static {p2}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/android/common/AppStore.smali:43:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/android/common/WebBrowser.smali:24:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/android/common/MailSend.smali:24:    invoke-static {v0}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:533:    invoke-static {p1}, Landroid/net/Uri;->parse(Ljava/lang/String;)Landroid/net/Uri;

### Pattern: Uri$Builder
- Matching lines: 300
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfmp.smali:531:    invoke-virtual {v2}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfmp.smali:540:    invoke-virtual {v2, v3, p4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfmp.smali:550:    invoke-virtual {v2, v1, p5}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfmp.smali:556:    invoke-virtual {v2}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:144:    invoke-virtual {v0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:176:    invoke-virtual {v0, p3, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:197:    invoke-virtual {v0, p1, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:200:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:224:    invoke-direct {v1, p0, v0, p1, p2}, Lcom/google/android/gms/internal/ads/zzcpe;-><init>(Lcom/google/android/gms/internal/ads/zzcpk;Landroid/net/Uri$Builder;Ljava/lang/String;Landroid/view/InputEvent;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:235:    invoke-direct {p2, p0, v0}, Lcom/google/android/gms/internal/ads/zzcpf;-><init>(Lcom/google/android/gms/internal/ads/zzcpk;Landroid/net/Uri$Builder;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:330:.method final synthetic zzd(Landroid/net/Uri$Builder;Ljava/lang/String;Landroid/view/InputEvent;Ljava/lang/Integer;)Lcom/google/common/util/concurrent/ListenableFuture;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:348:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:352:    invoke-virtual {p4}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:374:    invoke-virtual {p4, v0, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:393:    invoke-virtual {p4, v0, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:429:    invoke-virtual {p4, p2}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:435:    invoke-virtual {p4}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:451:    invoke-direct {p3, p1}, Lcom/google/android/gms/internal/ads/zzcpg;-><init>(Landroid/net/Uri$Builder;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:481:    invoke-virtual {p1, p2, p3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:484:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:495:.method final synthetic zze(Landroid/net/Uri$Builder;Ljava/lang/Throwable;)Lcom/google/common/util/concurrent/ListenableFuture;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:530:    invoke-virtual {p1, p2, v0}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpk.smali:533:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:227:    invoke-virtual {p0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:234:    invoke-virtual {v1, v2, v0}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:239:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1698:    invoke-virtual {v6}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1702:    invoke-virtual {v2, v12}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1706:    invoke-virtual {v2}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1725:    invoke-virtual {v6}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1729:    invoke-virtual {v2, v7}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1733:    invoke-virtual {v2}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1073:    new-instance v8, Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1076:    invoke-direct {v8}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1081:    invoke-virtual {v8, v10}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1088:    invoke-virtual {v8, v10}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1099:    invoke-virtual {v8, v10, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1108:    invoke-virtual {v3, v8, v10}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1117:    invoke-virtual {v3, v8, v10}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1131:    invoke-virtual {v3, v10, v8}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1171:    invoke-virtual {v3, v8, v10}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1182:    invoke-virtual {v3, v10, v8}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1189:    invoke-virtual {v3, v8, v0}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1196:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1203:    invoke-virtual {v0, v2, v4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1226:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1235:    invoke-virtual {v0, v2, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1244:    invoke-virtual {v0, v2, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1253:    invoke-virtual {v0, v2, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1264:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1282:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1304:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1329:    invoke-virtual {v0, v8, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1343:    invoke-virtual {v0, v2, v6}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1384:    invoke-virtual {v0, v8, v6}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1395:    invoke-virtual {v0, v8, v6}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1410:    invoke-virtual {v0, v2, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1447:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1464:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1522:    invoke-virtual {v0, v4, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1529:    invoke-virtual {v0, v3, v4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1536:    invoke-virtual {v0, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbvs.smali:1540:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpe.smali:12:.field public final synthetic zzb:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpe.smali:20:.method public synthetic constructor <init>(Lcom/google/android/gms/internal/ads/zzcpk;Landroid/net/Uri$Builder;Ljava/lang/String;Landroid/view/InputEvent;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpe.smali:27:    iput-object p2, p0, Lcom/google/android/gms/internal/ads/zzcpe;->zzb:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpe.smali:43:    iget-object v1, p0, Lcom/google/android/gms/internal/ads/zzcpe;->zzb:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpe.smali:51:    invoke-virtual {v0, v1, v2, v3, p1}, Lcom/google/android/gms/internal/ads/zzcpk;->zzd(Landroid/net/Uri$Builder;Ljava/lang/String;Landroid/view/InputEvent;Ljava/lang/Integer;)Lcom/google/common/util/concurrent/ListenableFuture;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbee.smali:176:    invoke-virtual {v1}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbee.smali:215:    invoke-virtual {v1, v3, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbee.smali:221:    invoke-virtual {v1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzawo.smali:351:    invoke-virtual {p1}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzawo.smali:356:    invoke-virtual {p1, v0, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzawo.smali:361:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpg.smali:10:.field public final synthetic zza:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpg.smali:14:.method public synthetic constructor <init>(Landroid/net/Uri$Builder;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpg.smali:19:    iput-object p1, p0, Lcom/google/android/gms/internal/ads/zzcpg;->zza:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpg.smali:44:    iget-object v0, p0, Lcom/google/android/gms/internal/ads/zzcpg;->zza:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpg.smali:49:    invoke-virtual {v0, p1, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpg.smali:52:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbjt.smali:165:    invoke-virtual {v1}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbjt.smali:169:    invoke-virtual {v0, v2, p1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbjt.smali:173:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcaf.smali:84:    invoke-virtual {p0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcaf.smali:89:    invoke-virtual {p0, p1, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcaf.smali:94:    invoke-virtual {p0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpw.smali:263:    invoke-virtual {v3}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpw.smali:278:    invoke-virtual {v3, v5, v4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpw.smali:283:    invoke-virtual {v3}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfgm.smali:307:    invoke-virtual {p0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfgm.smali:312:    invoke-virtual {p0, v0, p1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfgm.smali:317:    invoke-virtual {p0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpf.smali:12:.field public final synthetic zzb:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpf.smali:16:.method public synthetic constructor <init>(Lcom/google/android/gms/internal/ads/zzcpk;Landroid/net/Uri$Builder;)V
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpf.smali:23:    iput-object p2, p0, Lcom/google/android/gms/internal/ads/zzcpf;->zzb:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpf.smali:35:    iget-object v1, p0, Lcom/google/android/gms/internal/ads/zzcpf;->zzb:Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzcpf.smali:39:    invoke-virtual {v0, v1, p1}, Lcom/google/android/gms/internal/ads/zzcpk;->zze(Landroid/net/Uri$Builder;Ljava/lang/Throwable;)Lcom/google/common/util/concurrent/ListenableFuture;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzt.smali:447:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzt.smali:449:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzt.smali:452:    invoke-virtual {v0, p1}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzt.smali:481:    invoke-virtual {v0, v1, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzt.smali:487:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:553:.method private static zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:558:            "Landroid/net/Uri$Builder;",
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:584:    invoke-virtual {p0, p1, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:591:.method private static zza(Landroid/net/Uri$Builder;[Ljava/lang/String;Landroid/os/Bundle;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:596:            "Landroid/net/Uri$Builder;",
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:643:    invoke-static {p0, v2, v3, p3}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2785:    invoke-virtual {v3, p1}, Lcom/google/android/gms/measurement/internal/zzne;->zza(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2796:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2805:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2844:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2855:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2864:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2889:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2903:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2979:    invoke-static {v3, v4, v6, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:2993:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3007:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3022:    invoke-static {v3, v6, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3027:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3038:    invoke-static {v3, v4, v6, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3043:    invoke-static {v3, v4, p4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3072:    invoke-static {v3, p4, p3, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;[Ljava/lang/String;Landroid/os/Bundle;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3099:    invoke-static {v3, p1, p3, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;[Ljava/lang/String;Landroid/os/Bundle;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3117:    invoke-static {v3, p1, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3139:    invoke-static {v3, p1, p2, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3145:    invoke-virtual {v3}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3227:    invoke-virtual {v3, p1}, Lcom/google/android/gms/measurement/internal/zzne;->zza(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3238:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3247:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3286:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3297:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3306:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3331:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3345:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3421:    invoke-static {v3, v4, v6, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3435:    invoke-static {v3, v5, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3449:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3464:    invoke-static {v3, v6, v4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3469:    invoke-static {v3, v4, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3480:    invoke-static {v3, v4, v6, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3485:    invoke-static {v3, v4, p4, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3514:    invoke-static {v3, p4, p3, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;[Ljava/lang/String;Landroid/os/Bundle;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3541:    invoke-static {v3, p1, p3, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;[Ljava/lang/String;Landroid/os/Bundle;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3559:    invoke-static {v3, p1, v5, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3581:    invoke-static {v3, p1, p2, v2}, Lcom/google/android/gms/measurement/internal/zznt;->zza(Landroid/net/Uri$Builder;Ljava/lang/String;Ljava/lang/String;Ljava/util/Set;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zznt.smali:3587:    invoke-virtual {v3}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:53:    invoke-virtual {v0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:84:    invoke-virtual {v1, p1}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:87:    invoke-virtual {v1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:138:.method final zza(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:151:    new-instance v1, Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:153:    invoke-direct {v1}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:166:    invoke-virtual {v1, v2}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:209:    invoke-virtual {v1, v0}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:225:    invoke-virtual {v1, v0}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzne.smali:239:    invoke-virtual {v1, p1}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:8995:    new-instance v1, Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:8997:    invoke-direct {v1}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9030:    invoke-virtual {v1, v3}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9044:    invoke-virtual {v3, v5}, Landroid/net/Uri$Builder;->encodedAuthority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9063:    invoke-virtual {v3, v2}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9072:    invoke-virtual {v2, v3, v5}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9081:    invoke-virtual {v2, v3, v5}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9090:    invoke-virtual {v2, v3, v5}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzng.smali:9093:    invoke-virtual {v1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1098:    new-instance p1, Landroid/net/Uri$Builder;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1100:    invoke-direct {p1}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1104:    invoke-virtual {p1, v0}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1127:    invoke-virtual {p1, v0}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1133:    invoke-virtual {p1, v0}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1137:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:741:    new-instance p1, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:743:    invoke-direct {p1}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:749:    invoke-virtual {p1, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:755:    invoke-virtual {p1, v1}, Landroid/net/Uri$Builder;->encodedAuthority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:761:    invoke-virtual {p1, v0}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:763:    invoke-virtual {p1, p2}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:767:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:812:    invoke-virtual {p1, v0, p3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:852:    invoke-virtual {p1, p4, p3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/adjust/sdk/network/ActivityPackageSender.smali:857:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2452:    new-instance v5, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2455:    invoke-direct {v5}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2460:    invoke-virtual {v5, v7}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2467:    invoke-virtual {v5, v7}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2472:    invoke-virtual {v5, v0}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2477:    invoke-virtual {v0, p1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2488:    invoke-virtual {v0, v5, v3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2493:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/identifier/zza.smali:36:    invoke-virtual {v1}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/identifier/zza.smali:69:    invoke-virtual {v1, v3, v4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/identifier/zza.smali:75:    invoke-virtual {v1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/util/logging/csi/CsiUrlBuilder.smali:52:    invoke-virtual {v0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/util/logging/csi/CsiUrlBuilder.smali:91:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/util/logging/csi/CsiUrlBuilder.smali:97:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/signalgeneration/zzab.smali:1702:    invoke-virtual {p0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/signalgeneration/zzab.smali:1707:    invoke-virtual {p0, p1, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/nonagon/signalgeneration/zzab.smali:1712:    invoke-virtual {p0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:197:    invoke-virtual {p2}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:338:    invoke-virtual {p2, v0, p1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:343:    invoke-virtual {p2, p1, p3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:348:    invoke-virtual {p2, p1, p4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:351:    invoke-virtual {p2}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:504:    invoke-virtual {p4}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:511:    invoke-virtual {p4, v0, p3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:516:    invoke-virtual {p4}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzau.smali:720:    new-instance p2, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzau.smali:723:    invoke-direct {p2}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzau.smali:725:    invoke-virtual {p2, p1}, Landroid/net/Uri$Builder;->encodedQuery(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzau.smali:729:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1565:    new-instance p0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1568:    invoke-direct {p0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1573:    invoke-virtual {p0, p1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1580:    invoke-virtual {p0, p1}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1589:    invoke-virtual {p0, p1, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1620:    invoke-virtual {p0, p2, p4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/client/zzf.smali:1626:    invoke-virtual {p0}, Landroid/net/Uri$Builder;->toString()Ljava/lang/String;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:835:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:837:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:842:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:855:    invoke-virtual {v1, v2}, Landroid/net/Uri$Builder;->appendEncodedPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:866:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:877:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:888:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:926:    invoke-virtual {v0, v3, v4}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/zzt.smali:932:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/common/GoogleApiAvailabilityLight.smali:266:    invoke-virtual {p3}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/GoogleApiAvailabilityLight.smali:273:    invoke-virtual {p3, v0, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/GoogleApiAvailabilityLight.smali:287:    invoke-virtual {p3, v0, p1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/GoogleApiAvailabilityLight.smali:291:    invoke-virtual {p3}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:15:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:17:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:22:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:28:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/zzah.smali:32:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/gms/common/internal/ResourceUtils.smali:15:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/ResourceUtils.smali:17:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/gms/common/internal/ResourceUtils.smali:22:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/ResourceUtils.smali:29:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/ResourceUtils.smali:36:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/gms/common/internal/ResourceUtils.smali:41:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/com/google/android/datatransport/runtime/scheduling/jobscheduling/AlarmManagerScheduler.smali:130:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/datatransport/runtime/scheduling/jobscheduling/AlarmManagerScheduler.smali:132:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/com/google/android/datatransport/runtime/scheduling/jobscheduling/AlarmManagerScheduler.smali:141:    invoke-virtual {v0, v1, v2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/datatransport/runtime/scheduling/jobscheduling/AlarmManagerScheduler.smali:159:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/datatransport/runtime/scheduling/jobscheduling/AlarmManagerScheduler.smali:182:    invoke-virtual {v0, v3, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/com/google/android/datatransport/runtime/scheduling/jobscheduling/AlarmManagerScheduler.smali:195:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1746:    new-instance v2, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1748:    invoke-direct {v2}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1753:    invoke-virtual {v2, v3}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1758:    invoke-virtual {v2, v1}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1765:    invoke-virtual {v1, v2}, Landroid/net/Uri$Builder;->query(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1770:    invoke-virtual {v1, v2}, Landroid/net/Uri$Builder;->fragment(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1782:    invoke-virtual {v1, v2}, Landroid/net/Uri$Builder;->appendEncodedPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1788:    invoke-virtual {v1, v2}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1810:    invoke-virtual {v1, p2}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1824:    invoke-virtual {v1, p1, p2}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/appcompat/widget/SuggestionsAdapter.smali:1828:    invoke-virtual {v1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider.smali:86:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider.smali:88:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider.smali:93:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider.smali:120:    invoke-virtual {v0, p0}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider.smali:125:    invoke-virtual {p0, p1}, Landroid/net/Uri$Builder;->path(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider.smali:130:    invoke-virtual {p0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:368:    invoke-virtual {p0}, Landroid/net/Uri;->buildUpon()Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:374:    invoke-virtual {p0, p1, p3}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:378:    invoke-virtual {p0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/content/FileProvider$SimplePathStrategy.smali:419:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/content/FileProvider$SimplePathStrategy.smali:421:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/androidx/core/content/FileProvider$SimplePathStrategy.smali:425:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/content/FileProvider$SimplePathStrategy.smali:432:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/content/FileProvider$SimplePathStrategy.smali:436:    invoke-virtual {v0, p1}, Landroid/net/Uri$Builder;->encodedPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/content/FileProvider$SimplePathStrategy.smali:440:    invoke-virtual {p1}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:492:    new-instance v8, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:494:    invoke-direct {v8}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:498:    invoke-virtual {v8, v9}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:503:    invoke-virtual {v8, v0}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:508:    invoke-virtual {v8}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:513:    new-instance v8, Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:515:    invoke-direct {v8}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:517:    invoke-virtual {v8, v9}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:522:    invoke-virtual {v8, v0}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:529:    invoke-virtual {v0, v8}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:534:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:131:    new-instance v0, Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:133:    invoke-direct {v0}, Landroid/net/Uri$Builder;-><init>()V
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:138:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->scheme(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:145:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->authority(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:152:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:159:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:166:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:173:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:180:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:191:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:198:    invoke-virtual {v0, v1}, Landroid/net/Uri$Builder;->appendPath(Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:215:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:232:    invoke-virtual {v0, v2, v1}, Landroid/net/Uri$Builder;->appendQueryParameter(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri$Builder;
output/step10/original-smali/classes3/com/google/firebase/sessions/settings/RemoteSettingsFetcher.smali:239:    invoke-virtual {v0}, Landroid/net/Uri$Builder;->build()Landroid/net/Uri;

### Pattern: withAppendedPath
- Matching lines: 0

### Pattern: buildChildDocumentsUri
- Matching lines: 12
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:343:    invoke-static {v0, v2}, Landroid/provider/DocumentsContract;->buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:27:.method static buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:31:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:38:.method static buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:42:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:31:.method public static buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:35:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:42:.method public static buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:46:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildChildDocumentsUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:59:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:402:    invoke-static {v1, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1197:    invoke-static {v2, p1}, Landroid/provider/DocumentsContract;->buildChildDocumentsUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;

### Pattern: buildDocumentUri
- Matching lines: 15
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:392:    invoke-static {v1, v0}, Landroid/provider/DocumentsContract;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentFile.smali:65:    invoke-static {p1, v1}, Landroid/provider/DocumentsContract;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:27:.method public static buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl.smali:31:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:49:.method static buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:53:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:53:.method public static buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:57:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi19Impl;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:64:.method public static buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:68:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildDocumentUriUsingTree(Landroid/net/Uri;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:237:    invoke-static {v8, v6}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:356:    invoke-static {v8, v14}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:378:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:392:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:829:    invoke-static {v8, v1}, Landroid/provider/DocumentsContract;->buildDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;

### Pattern: buildRootsUri
- Matching lines: 0

### Pattern: buildTreeDocumentUri
- Matching lines: 4
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:60:.method public static buildTreeDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl.smali:64:    invoke-static {p0, p1}, Landroid/provider/DocumentsContract;->buildTreeDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:75:.method public static buildTreeDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;
output/step10/original-smali/classes/androidx/core/provider/DocumentsContractCompat.smali:79:    invoke-static {p0, p1}, Landroidx/core/provider/DocumentsContractCompat$DocumentsContractApi21Impl;->buildTreeDocumentUri(Ljava/lang/String;Ljava/lang/String;)Landroid/net/Uri;

### Pattern: .documents
- Matching lines: 3
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:41:    const-string v2, ".documents"
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:392:    const-string v2, ".documents"
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1187:    const-string v3, ".documents"

### Pattern: .efootxi.update
- Matching lines: 4
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:107:    const-string v1, ".efootxi.update"
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:189:    const-string v1, ".efootxi.update"
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:15:.field static final AUTHORITY_SUFFIX:Ljava/lang/String; = ".efootxi.update"
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/ApkUpdater.smali:1119:    const-string v1, ".efootxi.update"

### Pattern: content://
- Matching lines: 8
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzhf.smali:59:    const-string v4, "content://com.google.android.gms.phenotype/"
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgh.smali:21:    const-string v0, "content://com.google.android.gsf.gservices"
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzgh.smali:30:    const-string v0, "content://com.google.android.gsf.gservices/prefix"
output/step10/original-smali/classes/com/adjust/sdk/InstallReferrerHuawei.smali:17:.field private static final REFERRER_PROVIDER_URI:Ljava/lang/String; = "content://com.huawei.appmarket.commondata/item/5"
output/step10/original-smali/classes/com/adjust/sdk/InstallReferrerHuawei.smali:146:    const-string v0, "content://com.huawei.appmarket.commondata/item/5"
output/step10/original-smali/classes/com/adjust/sdk/DeviceInfo.smali:621:    const-string p1, "content://com.facebook.katana.provider.AttributionIdProvider"
output/step10/original-smali/classes/com/adjust/sdk/PreinstallUtil.smali:57:    const-string v1, "content://%s/%s"
output/step10/original-smali/classes/com/adjust/sdk/PreinstallUtil.smali:1064:    const-string v3, "content://%s/%s"

### Pattern: openFile
- Matching lines: 29
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zzch.smali:877:.method public final openFile(Lcom/google/android/gms/drive/DriveFile;I)Lcom/google/android/gms/tasks/Task;
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zzch.smali:905:.method public final openFile(Lcom/google/android/gms/drive/DriveFile;ILcom/google/android/gms/drive/events/OpenFileCallback;)Lcom/google/android/gms/tasks/Task;
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:267:.method public openFile(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/com/adjust/sdk/Util.smali:2238:    invoke-virtual {p0, p1}, Landroid/content/Context;->openFileInput(Ljava/lang/String;)Ljava/io/FileInputStream;
output/step10/original-smali/classes/com/adjust/sdk/Util.smali:2654:    invoke-virtual {p1, p2, v0}, Landroid/content/Context;->openFileOutput(Ljava/lang/String;I)Ljava/io/FileOutputStream;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:224:    invoke-virtual {p1, v1}, Landroid/content/Context;->openFileInput(Ljava/lang/String;)Ljava/io/FileInputStream;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/util/zzay.smali:294:    invoke-virtual {p1, v2, v3}, Landroid/content/Context;->openFileOutput(Ljava/lang/String;I)Ljava/io/FileOutputStream;
output/step10/original-smali/classes/com/google/android/gms/drive/DriveResourceClient.smali:307:.method public abstract openFile(Lcom/google/android/gms/drive/DriveFile;I)Lcom/google/android/gms/tasks/Task;
output/step10/original-smali/classes/com/google/android/gms/drive/DriveResourceClient.smali:323:.method public abstract openFile(Lcom/google/android/gms/drive/DriveFile;ILcom/google/android/gms/drive/events/OpenFileCallback;)Lcom/google/android/gms/tasks/Task;
output/step10/original-smali/classes/com/android/vending/expansion/zipfile/APEZProvider.smali:425:.method public openFile(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/appcompat/widget/ActivityChooserModel.smali:580:    invoke-virtual {v1, v2}, Landroid/content/Context;->openFileInput(Ljava/lang/String;)Ljava/io/FileInputStream;
output/step10/original-smali/classes/androidx/appcompat/widget/ActivityChooserModel$PersistHistoryAsyncTask.smali:87:    invoke-virtual {v7, p1, v3}, Landroid/content/Context;->openFileOutput(Ljava/lang/String;I)Ljava/io/FileOutputStream;
output/step10/original-smali/classes/androidx/appcompat/app/AppLocalesStorageHelper.smali:71:    invoke-virtual {p0, v5, v4}, Landroid/content/Context;->openFileOutput(Ljava/lang/String;I)Ljava/io/FileOutputStream;
output/step10/original-smali/classes/androidx/appcompat/app/AppLocalesStorageHelper.smali:227:    invoke-virtual {p0, v0}, Landroid/content/Context;->openFileInput(Ljava/lang/String;)Ljava/io/FileInputStream;
output/step10/original-smali/classes/androidx/webkit/DropDataContentProvider.smali:115:.method public openFile(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/webkit/DropDataContentProvider.smali:128:    invoke-interface {p2, p0, p1}, Lorg/chromium/support_lib_boundary/DropDataContentProviderBoundaryInterface;->openFile(Landroid/content/ContentProvider;Landroid/net/Uri;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/webkit/WebViewAssetLoader$InternalStoragePathHandler.smali:298:    invoke-static {v2}, Landroidx/webkit/internal/AssetHelper;->openFile(Ljava/io/File;)Ljava/io/InputStream;
output/step10/original-smali/classes/androidx/webkit/internal/AssetHelper.smali:215:.method public static openFile(Ljava/io/File;)Ljava/io/InputStream;
output/step10/original-smali/classes/androidx/browser/browseractions/BrowserServiceFileProvider$1.smali:57:    invoke-virtual {v0, v1, v2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:902:.method public openFile(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatUtil.smali:384:    invoke-static {p0, p2, v0, p1}, Landroidx/core/graphics/TypefaceCompatUtil$Api19Impl;->openFileDescriptor(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatUtil$Api19Impl.smali:27:.method static openFileDescriptor(Landroid/content/ContentResolver;Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatUtil$Api19Impl.smali:36:    invoke-virtual {p0, p1, p2, p3}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatApi21Impl.smali:525:    invoke-virtual {p4, p3, v0, p2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatApi29Impl.smali:323:    invoke-virtual {p1, v5, v6, p2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes/androidx/core/graphics/TypefaceCompatApi26Impl.smali:609:    invoke-virtual {p1, p4, v0, p2}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;Landroid/os/CancellationSignal;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes3/org/chromium/support_lib_boundary/DropDataContentProviderBoundaryInterface.smali:25:.method public abstract openFile(Landroid/content/ContentProvider;Landroid/net/Uri;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:594:    invoke-virtual {v7, v1, v3}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/DocumentProviderChecks.smali:648:    invoke-virtual {v7, v1, v3}, Landroid/content/ContentResolver;->openFileDescriptor(Landroid/net/Uri;Ljava/lang/String;)Landroid/os/ParcelFileDescriptor;

### Pattern: queryRoots
- Matching lines: 1
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1291:.method public queryRoots([Ljava/lang/String;)Landroid/database/Cursor;

### Pattern: queryChildDocuments
- Matching lines: 1
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1021:.method public queryChildDocuments(Ljava/lang/String;[Ljava/lang/String;Ljava/lang/String;)Landroid/database/Cursor;

### Pattern: queryDocument
- Matching lines: 1
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:1224:.method public queryDocument(Ljava/lang/String;[Ljava/lang/String;)Landroid/database/Cursor;

### Pattern: getType
- Matching lines: 611
output/step10/original-smali/classes2/com/google/firebase/components/EventBus.smali:90:    invoke-virtual {p1}, Lcom/google/firebase/events/Event;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/firebase/components/RestrictedComponentContainer$RestrictedPublisher.smali:75:    invoke-virtual {p1}, Lcom/google/firebase/events/Event;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/common/eventbus/SubscriberRegistry.smali:320:    invoke-virtual {p0}, Lcom/google/common/reflect/TypeToken;->getTypes()Lcom/google/common/reflect/TypeToken$TypeSet;
output/step10/original-smali/classes2/com/google/common/eventbus/SubscriberRegistry$2.smali:58:    invoke-virtual {p1}, Lcom/google/common/reflect/TypeToken;->getTypes()Lcom/google/common/reflect/TypeToken$TypeSet;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:434:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:1178:    invoke-virtual {p0}, Lcom/google/common/reflect/TypeToken;->getTypes()Lcom/google/common/reflect/TypeToken$TypeSet;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:1329:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:1641:    invoke-virtual {p1}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:1654:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:1799:    invoke-virtual {p0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:2385:.method public final getType()Ljava/lang/reflect/Type;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:2394:.method public final getTypes()Lcom/google/common/reflect/TypeToken$TypeSet;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:2484:    invoke-virtual {p1}, Lcom/google/common/reflect/TypeToken;->getType()Ljava/lang/reflect/Type;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:2676:    invoke-virtual {p0}, Lcom/google/common/reflect/TypeToken;->getType()Ljava/lang/reflect/Type;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken.smali:2695:    invoke-virtual {p0}, Lcom/google/common/reflect/TypeToken;->getType()Ljava/lang/reflect/Type;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable$MethodInvokable.smali:100:.method public final getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable$MethodInvokable.smali:113:    invoke-virtual {v0}, Ljava/lang/reflect/Method;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable.smali:435:.method public abstract getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken$InterfaceSet.smali:92:    invoke-virtual {v0}, Lcom/google/common/reflect/TypeToken;->getTypes()Lcom/google/common/reflect/TypeToken$TypeSet;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable$ConstructorInvokable.smali:216:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable$ConstructorInvokable.smali:247:.method public final getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable$ConstructorInvokable.smali:262:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Invokable$ConstructorInvokable.smali:269:    invoke-virtual {v1}, Ljava/lang/reflect/Constructor;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeToken$ClassSet.smali:72:    invoke-virtual {v0}, Lcom/google/common/reflect/TypeToken;->getTypes()Lcom/google/common/reflect/TypeToken$TypeSet;
output/step10/original-smali/classes2/com/google/common/reflect/Types$JavaVersion$3.smali:51:    const-string v1, "getTypeName"
output/step10/original-smali/classes2/com/google/common/reflect/Types$JavaVersion$3.smali:100:    const-string v0, "Type.getTypeName should be available in Java 8"
output/step10/original-smali/classes2/com/google/common/reflect/Types$TypeVariableImpl.smali:271:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/common/reflect/TypeResolver$TypeMappingIntrospector.smali:47:.method static getTypeMappings(Ljava/lang/reflect/Type;)Lcom/google/common/collect/ImmutableMap;
output/step10/original-smali/classes2/com/google/common/reflect/TypeResolver$TypeMappingIntrospector.smali:214:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeResolver.smali:101:    invoke-static {p0}, Lcom/google/common/reflect/TypeResolver$TypeMappingIntrospector;->getTypeMappings(Ljava/lang/reflect/Type;)Lcom/google/common/collect/ImmutableMap;
output/step10/original-smali/classes2/com/google/common/reflect/TypeResolver.smali:210:    invoke-static {p0}, Lcom/google/common/reflect/TypeResolver$TypeMappingIntrospector;->getTypeMappings(Ljava/lang/reflect/Type;)Lcom/google/common/collect/ImmutableMap;
output/step10/original-smali/classes2/com/google/common/reflect/Types$ParameterizedTypeImpl.smali:78:    invoke-virtual {p2}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Types$NativeTypeVariableEquals.smali:37:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/TypeResolver$WildcardCapturer.smali:200:    invoke-virtual {v0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes2/com/google/common/reflect/Parameter.smali:327:.method public getType()Lcom/google/common/reflect/TypeToken;
output/step10/original-smali/classes2/com/google/android/gms/location/ActivityRecognitionResult.smali:675:    invoke-virtual {v1}, Lcom/google/android/gms/location/DetectedActivity;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/location/DetectedActivity.smali:126:.method public getType()I
output/step10/original-smali/classes2/com/google/android/gms/location/DetectedActivity.smali:180:    invoke-virtual {p0}, Lcom/google/android/gms/location/DetectedActivity;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/location/zzq.smali:69:    invoke-virtual {p1}, Lcom/google/android/gms/location/DetectedActivity;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/location/zzq.smali:77:    invoke-virtual {p2}, Lcom/google/android/gms/location/DetectedActivity;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/nearby/messages/EddystoneUid.smali:85:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/messages/Message;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/nearby/messages/IBeaconId.smali:77:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/messages/Message;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/nearby/messages/audio/AudioBytes.smali:73:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/messages/Message;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/nearby/messages/Message.smali:338:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/nearby/messages/Message.smali:485:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/messages/Message;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/nearby/messages/Message.smali:537:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/messages/Message;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/nearby/connection/Payload.smali:259:.method public getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcrz.smali:204:.method public final getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/play_billing/zzii.smali:490:    invoke-virtual {v0}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/play_billing/zzhe.smali:2491:    invoke-virtual {v2}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbza.smali:19:    invoke-interface {p1}, Lcom/google/android/gms/ads/rewarded/RewardItem;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbyt.smali:57:.method public final getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbyt.smali:79:    const-string v2, "Could not forward getType to RewardItem"
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzfl.smali:68:    invoke-virtual {p2}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzhdh.smali:544:    invoke-virtual {v0}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzazf.smali:60:    invoke-virtual {v4}, Landroid/content/pm/ApkChecksum;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbxh.smali:774:    invoke-virtual {p1}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1101:    invoke-virtual {v14}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzblk.smali:1132:    invoke-virtual {v14}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzhbo.smali:2535:    invoke-virtual {v4}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzpc.smali:53:    invoke-virtual {v4}, Landroid/media/AudioDeviceInfo;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzexc.smali:119:    invoke-virtual {v3}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbbd.smali:290:    invoke-static {v6}, Ljava/lang/Character;->getType(I)I
output/step10/original-smali/classes2/com/google/android/gms/internal/ads/zzbbd.smali:299:    invoke-static {v6}, Ljava/lang/Character;->getType(I)I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcvh$zze.smali:418:.method public final getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcvh$zzg.smali:333:.method public final getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcno.smali:82:    invoke-virtual {v0}, Lcom/google/android/gms/nearby/connection/Payload;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zzeg.smali:79:    invoke-interface {p1}, Lcom/google/android/gms/drive/events/DriveEvent;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zzee.smali:105:    invoke-interface {p1}, Lcom/google/android/gms/drive/events/DriveEvent;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zzee.smali:126:    invoke-interface {p1}, Lcom/google/android/gms/drive/events/DriveEvent;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zzlu.smali:4082:    invoke-virtual {v6}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/drive/zznd.smali:1347:    invoke-virtual {v0}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzna.smali:1055:    invoke-virtual {v0}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzll.smali:1610:    invoke-virtual {v2}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:28:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/connection/Payload;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:65:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/connection/Payload;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:133:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/connection/Payload;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:196:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/connection/Payload;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:235:    invoke-virtual {p0}, Lcom/google/android/gms/nearby/connection/Payload;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:267:    invoke-virtual {p0}, Lcom/google/android/gms/internal/zzcrz;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/internal/zzcsb.smali:293:    invoke-virtual {p0}, Lcom/google/android/gms/internal/zzcrz;->getType()I
output/step10/original-smali/classes2/com/google/android/gms/measurement/internal/zzan.smali:893:    invoke-interface {p1, p2}, Landroid/database/Cursor;->getType(I)I
output/step10/original-smali/classes2/com/google/android/gms/measurement/AppMeasurementContentProvider.smali:61:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes2/com/google/android/gms/plus/model/people/Person$Urls.smali:38:.method public abstract getType()I
output/step10/original-smali/classes2/com/google/android/gms/plus/model/people/Person$Organizations.smali:56:.method public abstract getType()I
output/step10/original-smali/classes2/com/google/android/play/core/appupdate/testing/FakeAppUpdateManager.smali:729:.method public getTypeForUpdateInProgress()Ljava/lang/Integer;
output/step10/original-smali/classes2/com/google/android/vending/expansion/downloader/SystemFacade.smali:114:    invoke-virtual {v0}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes2/com/google/android/vending/expansion/downloader/SystemFacade.smali:191:    invoke-virtual {v0}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:234:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity.smali:10836:    invoke-virtual {v1}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity.smali:14127:    invoke-virtual {v1}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity.smali:18276:    invoke-virtual {v0}, Landroid/hardware/Sensor;->getType()I
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity.smali:18366:    invoke-virtual {v0}, Landroid/hardware/Sensor;->getType()I
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity.smali:18390:    invoke-virtual {v0}, Landroid/hardware/Sensor;->getType()I
output/step10/original-smali/classes/com/epicgames/ue4/GameActivity$VirtualKeyboardInput$EmojiExcludeFilter.smali:57:    invoke-static {p4}, Ljava/lang/Character;->getType(C)I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementRef.smali:375:.method public final getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/Achievement.smali:92:.method public abstract getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:86:    invoke-interface {p1}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:198:    invoke-interface {p1}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:315:    invoke-interface {p0}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:357:    invoke-interface {p0}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:455:    invoke-interface {p0}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:533:    invoke-interface {p0}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:599:    invoke-interface {p1}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:603:    invoke-interface {p0}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:613:    invoke-interface {p0}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:819:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:863:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:888:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:916:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:941:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:1035:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:1056:.method public getType()I
output/step10/original-smali/classes/com/google/android/gms/games/achievement/AchievementEntity.smali:1139:    invoke-virtual {p0}, Lcom/google/android/gms/games/achievement/AchievementEntity;->getType()I
output/step10/original-smali/classes/com/google/android/gms/games/provider/PlayGamesInitProvider.smali:62:.method public final getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2592:    invoke-interface {v4, v11}, Landroid/database/Cursor;->getType(I)I
output/step10/original-smali/classes/com/google/android/gms/ads/MobileAdsInitProvider.smali:48:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/com/google/android/gms/ads/rewarded/RewardItem.smali:28:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes/com/google/android/gms/ads/rewarded/zza.smali:28:.method public final getType()Ljava/lang/String;
output/step10/original-smali/classes/com/google/android/gms/ads/internal/client/zzek.smali:294:.method public final getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/com/google/android/gms/auth/api/signin/GoogleSignInOptions.smali:573:    invoke-virtual {v1}, Lcom/google/android/gms/auth/api/signin/internal/GoogleSignInOptionsExtensionParcelable;->getType()I
output/step10/original-smali/classes/com/google/android/gms/auth/api/signin/internal/GoogleSignInOptionsExtensionParcelable.smali:75:.method public getType()I
output/step10/original-smali/classes/com/google/android/gms/auth/api/signin/internal/GoogleSignInOptionsExtensionParcelable.smali:101:    invoke-virtual {p0}, Lcom/google/android/gms/auth/api/signin/internal/GoogleSignInOptionsExtensionParcelable;->getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/ChangeEvent.smali:66:.method public final getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/DriveEventService.smali:124:    invoke-interface {p1}, Lcom/google/android/gms/drive/events/DriveEvent;->getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/zzb.smali:99:.method public final getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/DriveEvent.smali:9:.method public abstract getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/zzv.smali:115:.method public final getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/zzr.smali:99:.method public final getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/zzo.smali:62:.method public final getType()I
output/step10/original-smali/classes/com/google/android/gms/drive/events/CompletionEvent.smali:488:.method public final getType()I
output/step10/original-smali/classes/com/google/android/datatransport/cct/CctTransportBackend.smali:686:    invoke-virtual {p0}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes/com/android/billingclient/api/BillingClientImpl.smali:10069:    invoke-virtual/range {v21 .. v21}, Lcom/android/billingclient/api/SkuDetails;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/BillingClientImpl.smali:10628:    invoke-virtual {v6}, Lcom/android/billingclient/api/SkuDetails;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/BillingFlowParams$Builder.smali:186:    invoke-virtual {v5}, Lcom/android/billingclient/api/SkuDetails;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/BillingFlowParams$Builder.smali:219:    invoke-virtual {v11}, Lcom/android/billingclient/api/SkuDetails;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/BillingFlowParams$Builder.smali:230:    invoke-virtual {v11}, Lcom/android/billingclient/api/SkuDetails;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/BillingFlowParams$Builder.smali:292:    invoke-virtual {v11}, Lcom/android/billingclient/api/SkuDetails;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/DeveloperProvidedBillingDetails$Product.smali:113:    invoke-virtual {p1}, Lcom/android/billingclient/api/DeveloperProvidedBillingDetails$Product;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/DeveloperProvidedBillingDetails$Product.smali:158:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/SkuDetails.smali:387:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/UserChoiceDetails$Product.smali:135:    invoke-virtual {p1}, Lcom/android/billingclient/api/UserChoiceDetails$Product;->getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/billingclient/api/UserChoiceDetails$Product.smali:180:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/com/android/vending/expansion/zipfile/APEZProvider.smali:357:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/emoji2/text/flatbuffer/FlexBuffers$Reference.smali:1307:.method public getType()I
output/step10/original-smali/classes/androidx/emoji2/text/MetadataRepo.smali:308:.method getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/emoji2/text/EmojiMetadata.smali:119:    invoke-virtual {v0}, Landroidx/emoji2/text/MetadataRepo;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/emoji2/text/EmojiMetadata.smali:124:    invoke-virtual {p4}, Landroid/graphics/Paint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/emoji2/text/EmojiMetadata.smali:260:.method public getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/emoji2/text/EmojiMetadata.smali:266:    invoke-virtual {v0}, Landroidx/emoji2/text/MetadataRepo;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/startup/InitializationProvider.smali:31:.method public final getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:225:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/TreeDocumentFile.smali:233:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:139:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/SingleDocumentFile.smali:147:    invoke-static {v0, v1}, Landroidx/documentfile/provider/DocumentsContractApi19;->getType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/RawDocumentFile.smali:99:.method private static getTypeForName(Ljava/lang/String;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/RawDocumentFile.smali:339:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/RawDocumentFile.smali:363:    invoke-static {v0}, Landroidx/documentfile/provider/RawDocumentFile;->getTypeForName(Ljava/lang/String;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentsContractApi19.smali:307:.method public static getType(Landroid/content/Context;Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/documentfile/provider/DocumentFile.smali:160:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/activity/result/contract/ActivityResultContracts$PickMultipleVisualMedia.smali:272:    invoke-virtual {p1}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/activity/result/contract/ActivityResultContracts$PickVisualMedia.smali:183:    invoke-virtual {v0}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/appcompat/widget/SwitchCompat.smali:3480:    invoke-virtual {v0}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/appcompat/widget/SwitchCompat.smali:3488:    invoke-virtual {v0}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/appcompat/widget/SwitchCompat.smali:3502:    invoke-virtual {v0}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/appcompat/widget/TintTypedArray$Api21Impl.smali:38:.method static getType(Landroid/content/res/TypedArray;I)I
output/step10/original-smali/classes/androidx/appcompat/widget/TintTypedArray$Api21Impl.smali:42:    invoke-virtual {p0, p1}, Landroid/content/res/TypedArray;->getType(I)I
output/step10/original-smali/classes/androidx/appcompat/widget/ThemeUtils.smali:277:    invoke-static {}, Landroidx/appcompat/widget/ThemeUtils;->getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/appcompat/widget/ThemeUtils.smali:412:.method private static getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/appcompat/widget/TintTypedArray.smali:536:.method public getType(I)I
output/step10/original-smali/classes/androidx/appcompat/widget/TintTypedArray.smali:542:    invoke-static {v0, p1}, Landroidx/appcompat/widget/TintTypedArray$Api21Impl;->getType(Landroid/content/res/TypedArray;I)I
output/step10/original-smali/classes/androidx/fragment/app/FragmentTransitionCompat21.smali:42:    invoke-virtual {p0}, Landroid/transition/Transition;->getTargetTypes()Ljava/util/List;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptionsOrBuilder.smali:83:.method public abstract getTargets(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptionsOrBuilder.smali:102:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/UnsafeUtil.smali:596:    invoke-virtual {v0}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/BinaryReader$SafeHeapReader.smali:3412:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/BinaryReader$SafeHeapReader.smali:4316:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/AnyOrBuilder.smali:10:.method public abstract getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/AnyOrBuilder.smali:13:.method public abstract getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field$Builder.smali:642:.method public getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field$Builder.smali:650:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/Field;->getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field$Builder.smali:657:.method public getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field$Builder.smali:665:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/Field;->getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Builder.smali:438:.method public getType()Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Type;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Builder.smali:446:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto;->getType()Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Type;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Builder.smali:453:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Builder.smali:461:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Builder.smali:468:.method public getTypeNameBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Builder.smali:476:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto;->getTypeNameBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldOrBuilder.smali:74:.method public abstract getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldOrBuilder.smali:77:.method public abstract getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:1:.class final Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:11:    value = Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:16:    name = "OptionTargetTypeVerifier"
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:29:    new-instance v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:31:    invoke-direct {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier;-><init>()V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:33:    sput-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier;->INSTANCE:Landroidx/datastore/preferences/protobuf/Internal$EnumVerifier;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier.smali:61:    invoke-static {p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->forNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldInfo.smali:1190:    invoke-virtual {v0}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldInfo.smali:1245:.method public getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration$Builder.smali:216:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration$Builder.smali:224:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration$Builder.smali:231:.method public getTypeBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration$Builder.smali:239:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration;->getTypeBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field.smali:633:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/Field;->getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field.smali:1860:.method public getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Field.smali:1869:.method public getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$1.smali:23:        "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$1.smali:41:.method public convert(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$1.smali:53:    invoke-static {p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->forNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$1.smali:60:    sget-object p1, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_UNKNOWN:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$1.smali:78:    invoke-virtual {p0, p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$1;->convert(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:1:.class public final enum Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:16:    name = "OptionTargetType"
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:21:        Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:28:        "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:36:.field private static final synthetic $VALUES:[Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:38:.field public static final enum TARGET_TYPE_ENUM:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:40:.field public static final enum TARGET_TYPE_ENUM_ENTRY:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:46:.field public static final enum TARGET_TYPE_EXTENSION_RANGE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:50:.field public static final enum TARGET_TYPE_FIELD:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:54:.field public static final enum TARGET_TYPE_FILE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:58:.field public static final enum TARGET_TYPE_MESSAGE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:62:.field public static final enum TARGET_TYPE_METHOD:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:66:.field public static final enum TARGET_TYPE_ONEOF:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:70:.field public static final enum TARGET_TYPE_SERVICE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:74:.field public static final enum TARGET_TYPE_UNKNOWN:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:82:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:98:    new-instance v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:104:    invoke-direct {v0, v1, v2, v2}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:106:    sput-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_UNKNOWN:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:109:    new-instance v1, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:115:    invoke-direct {v1, v2, v3, v3}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:117:    sput-object v1, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_FILE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:120:    new-instance v2, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:126:    invoke-direct {v2, v3, v4, v4}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:128:    sput-object v2, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_EXTENSION_RANGE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:131:    new-instance v3, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:137:    invoke-direct {v3, v4, v5, v5}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:139:    sput-object v3, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_MESSAGE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:142:    new-instance v4, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:148:    invoke-direct {v4, v5, v6, v6}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:150:    sput-object v4, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_FIELD:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:153:    new-instance v5, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:159:    invoke-direct {v5, v6, v7, v7}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:161:    sput-object v5, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_ONEOF:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:164:    new-instance v6, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:170:    invoke-direct {v6, v7, v8, v8}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:172:    sput-object v6, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_ENUM:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:175:    new-instance v7, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:181:    invoke-direct {v7, v8, v9, v9}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:183:    sput-object v7, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_ENUM_ENTRY:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:186:    new-instance v8, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:192:    invoke-direct {v8, v9, v10, v10}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:194:    sput-object v8, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_SERVICE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:197:    new-instance v9, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:203:    invoke-direct {v9, v10, v11, v11}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;-><init>(Ljava/lang/String;II)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:205:    sput-object v9, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_METHOD:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:208:    filled-new-array/range {v0 .. v9}, [Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:212:    sput-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->$VALUES:[Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:215:    new-instance v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:217:    invoke-direct {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1;-><init>()V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:219:    sput-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->internalValueMap:Landroidx/datastore/preferences/protobuf/Internal$EnumLiteMap;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:249:    iput p3, p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->value:I
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:254:.method public static forNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:273:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_METHOD:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:279:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_SERVICE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:285:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_ENUM_ENTRY:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:291:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_ENUM:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:297:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_ONEOF:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:303:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_FIELD:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:309:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_MESSAGE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:315:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_EXTENSION_RANGE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:321:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_FILE:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:327:    sget-object p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_UNKNOWN:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:354:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:360:    sget-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->internalValueMap:Landroidx/datastore/preferences/protobuf/Internal$EnumLiteMap;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:369:    sget-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$OptionTargetTypeVerifier;->INSTANCE:Landroidx/datastore/preferences/protobuf/Internal$EnumVerifier;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:374:.method public static valueOf(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:389:    invoke-static {p0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->forNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:396:.method public static valueOf(Ljava/lang/String;)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:408:    const-class v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:414:    check-cast p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:419:.method public static values()[Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:423:    sget-object v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->$VALUES:[Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:425:    invoke-virtual {v0}, [Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->clone()Ljava/lang/Object;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:429:    check-cast v0, [Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType.smali:440:    iget v0, p0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->value:I
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/JavaType.smali:383:.method public getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldType.smali:1506:    invoke-virtual {p0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldType.smali:1671:    invoke-virtual {p1}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldType.smali:1678:    invoke-virtual {v1}, Landroidx/datastore/preferences/protobuf/JavaType;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldType.smali:1913:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/JavaType;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/FieldType.smali:1917:    invoke-virtual {p1}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any$Builder.smali:90:.method public getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any$Builder.smali:98:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/Any;->getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any$Builder.smali:105:.method public getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any$Builder.smali:113:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/Any;->getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto.smali:641:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto.smali:1921:.method public getType()Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Type;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto.smali:1940:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto.smali:1949:.method public getTypeNameBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:26:        Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;,
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:89:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:379:.method static synthetic access$39500(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;ILandroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:383:    invoke-direct {p0, p1, p2}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->setTargets(ILandroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:388:.method static synthetic access$39600(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:392:    invoke-direct {p0, p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->addTargets(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:625:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:649:    check-cast v0, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:654:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->getNumber()I
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:750:.method private addTargets(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:770:    invoke-virtual {p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->getNumber()I
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2003:.method private setTargets(ILandroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2025:    invoke-virtual {p2}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->getNumber()I
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2267:    invoke-static {}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->internalGetVerifier()Landroidx/datastore/preferences/protobuf/Internal$EnumVerifier;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2546:.method public getTargets(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2564:    invoke-static {p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->forNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2571:    sget-object p1, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->TARGET_TYPE_UNKNOWN:Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions.smali:2596:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1.smali:1:.class Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1.smali:11:    value = Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1.smali:23:        "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1.smali:41:.method public findValueByNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1.smali:53:    invoke-static {p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;->forNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1.smali:72:    invoke-virtual {p0, p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType$1;->findValueByNumber(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration.smali:321:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration.smali:1150:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$Declaration.smali:1159:.method public getTypeBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Reader.smali:410:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Reader.smali:448:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Reader.smali:688:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any.smali:152:    invoke-virtual {v0}, Landroidx/datastore/preferences/protobuf/Any;->getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any.smali:823:.method public getTypeUrl()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/Any.smali:832:.method public getTypeUrlBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$DeclarationOrBuilder.smali:36:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$ExtensionRangeOptions$DeclarationOrBuilder.smali:39:.method public abstract getTypeBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/CodedInputStreamReader.smali:2884:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/CodedInputStreamReader.smali:3858:            "targetType",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:6993:    invoke-virtual {v12}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:7007:    invoke-virtual {v12}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:7017:    invoke-virtual {v12}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:7111:    invoke-virtual {v2}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:7133:    invoke-virtual {v2}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:7145:    invoke-virtual {v2}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:8338:    invoke-virtual {v2}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:10811:    invoke-virtual {p0}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/MessageSchema.smali:10850:    invoke-virtual {p0}, Landroidx/datastore/preferences/protobuf/FieldInfo;->getType()Landroidx/datastore/preferences/protobuf/FieldType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProtoOrBuilder.smali:60:.method public abstract getType()Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProto$Type;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProtoOrBuilder.smali:63:.method public abstract getTypeName()Ljava/lang/String;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldDescriptorProtoOrBuilder.smali:66:.method public abstract getTypeNameBytes()Landroidx/datastore/preferences/protobuf/ByteString;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:108:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:282:.method public addTargets(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:301:    # invokes: Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->addTargets(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:302:    invoke-static {v0, p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->access$39600(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:865:.method public getTargets(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:881:    invoke-virtual {v0, p1}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->getTargets(I)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:909:            "Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;",
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:1637:.method public setTargets(ILandroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder;
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:1658:    # invokes: Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->setTargets(ILandroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$Builder.smali:1659:    invoke-static {v0, p1, p2}, Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;->access$39500(Landroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions;ILandroidx/datastore/preferences/protobuf/DescriptorProtos$FieldOptions$OptionTargetType;)V
output/step10/original-smali/classes/androidx/versionedparcelable/VersionedParcel.smali:400:.method private getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/versionedparcelable/VersionedParcel.smali:782:    invoke-direct {p0, v0}, Landroidx/versionedparcelable/VersionedParcel;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/versionedparcelable/VersionedParcel.smali:2661:    invoke-direct {p0, v2}, Landroidx/versionedparcelable/VersionedParcel;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/webkit/DropDataContentProvider.smali:79:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/webkit/DropDataContentProvider.smali:87:    invoke-interface {v0, p1}, Lorg/chromium/support_lib_boundary/DropDataContentProviderBoundaryInterface;->getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/webkit/WebViewCompat.smali:1077:    invoke-virtual {p1}, Landroidx/webkit/WebMessageCompat;->getType()I
output/step10/original-smali/classes/androidx/webkit/WebViewCompat.smali:1102:    invoke-virtual {p1}, Landroidx/webkit/WebMessageCompat;->getType()I
output/step10/original-smali/classes/androidx/webkit/internal/WebMessagePayloadAdapter.smali:154:.method public getType()I
output/step10/original-smali/classes/androidx/webkit/internal/WebMessageAdapter.smali:151:    invoke-interface {p0}, Lorg/chromium/support_lib_boundary/WebMessagePayloadBoundaryInterface;->getType()I
output/step10/original-smali/classes/androidx/webkit/internal/WebMessageAdapter.smali:225:    invoke-virtual {v0}, Landroidx/webkit/WebMessageCompat;->getType()I
output/step10/original-smali/classes/androidx/webkit/internal/WebMessageAdapter.smali:268:    invoke-virtual {v2}, Landroidx/webkit/WebMessageCompat;->getType()I
output/step10/original-smali/classes/androidx/webkit/internal/WebMessagePortImpl.smali:305:    invoke-virtual {p1}, Landroidx/webkit/WebMessageCompat;->getType()I
output/step10/original-smali/classes/androidx/webkit/internal/WebMessagePortImpl.smali:333:    invoke-virtual {p1}, Landroidx/webkit/WebMessageCompat;->getType()I
output/step10/original-smali/classes/androidx/webkit/WebMessageCompat.smali:231:.method public getType()I
output/step10/original-smali/classes/androidx/room/RoomDatabase.smali:107:        "getTypeConverter",
output/step10/original-smali/classes/androidx/room/RoomDatabase.smali:967:.method public getTypeConverter(Ljava/lang/Class;)Ljava/lang/Object;
output/step10/original-smali/classes/androidx/room/util/CursorUtil.smali:109:    invoke-interface {v1, v6}, Landroid/database/Cursor;->getType(I)I
output/step10/original-smali/classes/androidx/room/AutoClosingRoomOpenHelper$KeepAliveCursor.smali:67:        "getType",
output/step10/original-smali/classes/androidx/room/AutoClosingRoomOpenHelper$KeepAliveCursor.smali:394:.method public getType(I)I
output/step10/original-smali/classes/androidx/room/AutoClosingRoomOpenHelper$KeepAliveCursor.smali:399:    invoke-interface {v0, p1}, Landroid/database/Cursor;->getType(I)I
output/step10/original-smali/classes/androidx/vectordrawable/graphics/drawable/AnimatorInflaterCompat.smali:397:    invoke-virtual {p0}, Landroid/animation/Keyframe;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/vectordrawable/graphics/drawable/AnimatorInflaterCompat.smali:414:    invoke-virtual {p0}, Landroid/animation/Keyframe;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationCompat$Impl.smali:108:.method public getTypeMask()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationCompat$Impl30.smali:193:.method public getTypeMask()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationCompat$Impl30.smali:199:    invoke-virtual {v0}, Landroid/view/WindowInsetsAnimation;->getTypeMask()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationControllerCompat$Impl.smali:78:.method public getTypes()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationCompat.smali:192:.method public getTypeMask()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationCompat.smali:198:    invoke-virtual {v0}, Landroidx/core/view/WindowInsetsAnimationCompat$Impl;->getTypeMask()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationControllerCompat.smali:114:.method public getTypes()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationControllerCompat.smali:120:    invoke-virtual {v0}, Landroidx/core/view/WindowInsetsAnimationControllerCompat$Impl;->getTypes()I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityWindowInfoCompat.smali:431:.method public getType()I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityWindowInfoCompat.smali:439:    invoke-static {v0}, Landroidx/core/view/accessibility/AccessibilityWindowInfoCompat$Api21Impl;->getType(Landroid/view/accessibility/AccessibilityWindowInfo;)I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityWindowInfoCompat.smali:583:    invoke-virtual {p0}, Landroidx/core/view/accessibility/AccessibilityWindowInfoCompat;->getType()I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityNodeInfoCompat$RangeInfoCompat.smali:105:.method public getType()I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityNodeInfoCompat$RangeInfoCompat.smali:113:    invoke-virtual {v0}, Landroid/view/accessibility/AccessibilityNodeInfo$RangeInfo;->getType()I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityWindowInfoCompat$Api21Impl.smali:102:.method static getType(Landroid/view/accessibility/AccessibilityWindowInfo;)I
output/step10/original-smali/classes/androidx/core/view/accessibility/AccessibilityWindowInfoCompat$Api21Impl.smali:106:    invoke-virtual {p0}, Landroid/view/accessibility/AccessibilityWindowInfo;->getType()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationControllerCompat$Impl30.smali:124:.method public getTypes()I
output/step10/original-smali/classes/androidx/core/view/WindowInsetsAnimationControllerCompat$Impl30.smali:130:    invoke-interface {v0}, Landroid/view/WindowInsetsAnimationController;->getTypes()I
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:827:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/content/res/FontResourcesParserCompat.smali:43:.method private static getType(Landroid/content/res/TypedArray;I)I
output/step10/original-smali/classes/androidx/core/content/res/FontResourcesParserCompat.smali:47:    invoke-static {p0, p1}, Landroidx/core/content/res/FontResourcesParserCompat$Api21Impl;->getType(Landroid/content/res/TypedArray;I)I
output/step10/original-smali/classes/androidx/core/content/res/FontResourcesParserCompat.smali:158:    invoke-static {v0, v2}, Landroidx/core/content/res/FontResourcesParserCompat;->getType(Landroid/content/res/TypedArray;I)I
output/step10/original-smali/classes/androidx/core/content/res/ColorStateListInflaterCompat.smali:158:.method private static getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/core/content/res/ColorStateListInflaterCompat.smali:565:    invoke-static {}, Landroidx/core/content/res/ColorStateListInflaterCompat;->getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/core/content/res/FontResourcesParserCompat$Api21Impl.smali:27:.method static getType(Landroid/content/res/TypedArray;I)I
output/step10/original-smali/classes/androidx/core/content/res/FontResourcesParserCompat$Api21Impl.smali:31:    invoke-virtual {p0, p1}, Landroid/content/res/TypedArray;->getType(I)I
output/step10/original-smali/classes/androidx/core/content/res/ResourcesCompat.smali:479:    invoke-static {}, Landroidx/core/content/res/ResourcesCompat;->getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/core/content/res/ResourcesCompat.smali:692:.method private static getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/core/content/res/ResourcesCompat.smali:765:    invoke-static {}, Landroidx/core/content/res/ResourcesCompat;->getTypedValue()Landroid/util/TypedValue;
output/step10/original-smali/classes/androidx/core/content/IntentSanitizer.smali:657:    invoke-virtual {p1}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/app/ShareCompat$IntentReader.smali:672:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/app/ShareCompat$IntentReader.smali:678:    invoke-virtual {v0}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/app/NotificationCompat$BigPictureStyle.smali:215:    invoke-virtual {v1}, Landroidx/core/graphics/drawable/IconCompat;->getType()I
output/step10/original-smali/classes/androidx/core/app/NotificationCompatJellybean.smali:924:    invoke-virtual {v3}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes/androidx/core/app/NotificationCompat$Action.smali:206:    invoke-virtual {p1}, Landroidx/core/graphics/drawable/IconCompat;->getType()I
output/step10/original-smali/classes/androidx/core/app/ShareCompat$Api16Impl.smali:72:    invoke-virtual {p0}, Landroid/content/Intent;->getType()Ljava/lang/String;
output/step10/original-smali/classes/androidx/core/net/ConnectivityManagerCompat.smali:49:    invoke-virtual {p1}, Landroid/net/NetworkInfo;->getType()I
output/step10/original-smali/classes/androidx/core/text/PrecomputedTextCompat$Params.smali:392:    invoke-virtual {v0}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/core/text/PrecomputedTextCompat$Params.smali:403:    invoke-virtual {p1}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/core/text/PrecomputedTextCompat$Params.smali:415:    invoke-virtual {v0}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/core/text/PrecomputedTextCompat$Params.smali:423:    invoke-virtual {p1}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/core/text/PrecomputedTextCompat$Params.smali:541:    invoke-virtual {v0}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/core/text/PrecomputedTextCompat$Params.smali:739:    invoke-virtual {v2}, Landroid/text/TextPaint;->getTypeface()Landroid/graphics/Typeface;
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api28Impl.smali:53:.method static getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api28Impl.smali:59:    invoke-virtual {p0}, Landroid/graphics/drawable/Icon;->getType()I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api23Impl.smali:31:    invoke-static {p1}, Landroidx/core/graphics/drawable/IconCompat$Api23Impl;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api23Impl.smali:127:    invoke-static {p0}, Landroidx/core/graphics/drawable/IconCompat$Api23Impl;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api23Impl.smali:358:.method static getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api23Impl.smali:373:    invoke-static {p0}, Landroidx/core/graphics/drawable/IconCompat$Api28Impl;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat$Api23Impl.smali:388:    const-string v4, "getType"
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat.smali:366:    invoke-static {p0}, Landroidx/core/graphics/drawable/IconCompat$Api23Impl;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat.smali:1742:.method public getType()I
output/step10/original-smali/classes/androidx/core/graphics/drawable/IconCompat.smali:1755:    invoke-static {v0}, Landroidx/core/graphics/drawable/IconCompat$Api23Impl;->getType(Ljava/lang/Object;)I
output/step10/original-smali/classes5/com/chaquo/python/Reflector.smali:179:    invoke-virtual {v4}, Ljava/lang/reflect/Field;->getType()Ljava/lang/Class;
output/step10/original-smali/classes3/javax/jmdns/ServiceEvent.smali:71:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:471:    invoke-virtual {v2}, Ljavax/jmdns/impl/DNSRecord;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:475:    invoke-virtual {v2}, Ljavax/jmdns/impl/DNSRecord;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:3698:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:4667:    invoke-virtual {p1}, Ljavax/jmdns/impl/ServiceInfoImpl;->getTypeWithSubtype()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:5374:    invoke-virtual {p1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:5389:    invoke-virtual {p1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:6086:    invoke-virtual {v2}, Ljavax/jmdns/impl/JmDNSImpl$ServiceTypeEntry;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:6601:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:6627:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl.smali:6643:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl$ServiceCollector.smali:249:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceTypeListenerStatus.smali:88:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceTypeListenerStatus.smali:92:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceTypeListenerStatus.smali:142:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceTypeListenerStatus.smali:146:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSRecord$Service.smali:248:    invoke-virtual {v0}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/tasks/resolver/ServiceResolver.smali:71:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/tasks/resolver/TypeResolver.smali:83:    invoke-virtual {v3}, Ljavax/jmdns/impl/JmDNSImpl$ServiceTypeEntry;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSQuestion$Pointer.smali:126:    invoke-virtual {v1}, Ljavax/jmdns/impl/JmDNSImpl$ServiceTypeEntry;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSRecord$HostInformation.smali:84:    invoke-virtual {v0}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceListenerStatus.smali:177:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceListenerStatus.smali:286:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ListenerStatus$ServiceListenerStatus.smali:388:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:1907:    invoke-virtual {v0}, Ljavax/jmdns/impl/ServiceInfoImpl;->getTypeWithSubtype()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:1929:    invoke-virtual {v0}, Ljavax/jmdns/impl/ServiceInfoImpl;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:3391:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:3494:.method public getTypeWithSubtype()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:3547:    invoke-virtual {p0}, Ljavax/jmdns/impl/ServiceInfoImpl;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:4398:    invoke-virtual {p0}, Ljavax/jmdns/impl/ServiceInfoImpl;->getTypeWithSubtype()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceInfoImpl.smali:4992:    invoke-virtual {p2}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSEntry.smali:475:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl$ServiceTypeEntry.smali:131:    invoke-virtual {p0}, Ljavax/jmdns/impl/JmDNSImpl$ServiceTypeEntry;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/JmDNSImpl$ServiceTypeEntry.smali:219:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSRecord$Address.smali:138:    invoke-virtual {v0}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSRecord$Pointer.smali:86:    invoke-virtual {v0}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSQuestion.smali:212:    invoke-virtual {p3}, Ljavax/jmdns/impl/ServiceInfoImpl;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceEventImpl.smali:87:    invoke-virtual {p0}, Ljavax/jmdns/impl/ServiceEventImpl;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceEventImpl.smali:131:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/ServiceEventImpl.smali:211:    invoke-virtual {p0}, Ljavax/jmdns/impl/ServiceEventImpl;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/impl/DNSRecord$Text.smali:91:    invoke-virtual {v0}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:159:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:267:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:315:    invoke-virtual {v4}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:319:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:341:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:461:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:509:    invoke-virtual {v4}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:513:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:519:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:656:    invoke-virtual {v4}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:708:    invoke-virtual {v5}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:712:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:821:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:910:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:930:    invoke-virtual {v5}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:938:    invoke-virtual {v7}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:978:    invoke-virtual {v4}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:1005:    invoke-virtual {v1}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/JmDNSTest.smali:1305:    invoke-virtual {v2}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:146:    invoke-virtual {v6}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:214:    invoke-virtual {v8}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:218:    invoke-virtual {v6}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:516:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:564:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:590:    invoke-virtual {v3}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:687:    invoke-virtual {v4}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:755:    invoke-virtual {v6}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest.smali:759:    invoke-virtual {v4}, Ljavax/jmdns/ServiceInfo;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest$MockListener.smali:301:    invoke-virtual {v2}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest$MockListener.smali:369:    invoke-virtual {v2}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/test/TextUpdateTest$MockListener.smali:437:    invoke-virtual {v2}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/ServiceInfo.smali:654:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes3/javax/jmdns/ServiceInfo.smali:657:.method public abstract getTypeWithSubtype()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/provider/FirebaseInitProvider.smali:124:.method public getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/events/Event.smali:85:.method public getType()Ljava/lang/Class;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event.smali:66:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoCrashlyticsReportEncoder$CrashlyticsReportSessionEventApplicationExecutionExceptionEncoder.smali:124:    invoke-virtual {p1}, Lcom/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event$Application$Execution$Exception;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoValue_CrashlyticsReport_Session_Event$Builder.smali:57:    invoke-virtual {p1}, Lcom/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoValue_CrashlyticsReport_Session_Event_Application_Execution_Exception.smali:105:    invoke-virtual {p1}, Lcom/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event$Application$Execution$Exception;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoValue_CrashlyticsReport_Session_Event_Application_Execution_Exception.smali:237:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoValue_CrashlyticsReport_Session_Event.smali:101:    invoke-virtual {p1}, Lcom/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoValue_CrashlyticsReport_Session_Event.smali:238:.method public getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/CrashlyticsReport.smali:110:.method public getType()Lcom/google/firebase/crashlytics/internal/model/CrashlyticsReport$Type;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event$Application$Execution$Exception.smali:66:.method public abstract getType()Ljava/lang/String;
output/step10/original-smali/classes3/com/google/firebase/crashlytics/internal/model/AutoCrashlyticsReportEncoder$CrashlyticsReportSessionEventEncoder.smali:144:    invoke-virtual {p1}, Lcom/google/firebase/crashlytics/internal/model/CrashlyticsReport$Session$Event;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/org/chromium/support_lib_boundary/WebMessagePayloadBoundaryInterface.smali:24:.method public abstract getType()I
output/step10/original-smali/classes3/org/chromium/support_lib_boundary/DropDataContentProviderBoundaryInterface.smali:16:.method public abstract getType(Landroid/net/Uri;)Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/agreementdialog/ApplilinkAgreementDialog.smali:995:.method private static getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/agreementdialog/ApplilinkAgreementDialog.smali:1139:    invoke-static {}, Ljp/applilink/sdk/agreementdialog/ApplilinkAgreementDialog;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/agreementdialog/ApplilinkAgreementDialog.smali:2460:    invoke-static {}, Ljp/applilink/sdk/agreementdialog/ApplilinkAgreementDialog;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/recommend/RecommendNetworkCore.smali:1634:    invoke-virtual {v2}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/recommend/RecommendNetworkCore.smali:1942:    invoke-virtual {v1}, Ljp/applilink/sdk/common/ApplilinkConsts$AdType;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/recommend/RecommendNetworkCore.smali:2164:    invoke-virtual {v6}, Ljp/applilink/sdk/common/ApplilinkConsts$AdType;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/reward/RewardNetworkCore$9.smali:46:    invoke-virtual {p1}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:426:    invoke-virtual {p0}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/util/Utils.smali:458:    invoke-virtual {v3}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/adview/ApplilinkAdViewCore.smali:1436:    invoke-virtual {v3}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/adview/ApplilinkAdViewOwn.smali:1849:    invoke-virtual {v7}, Ljp/applilink/sdk/common/ApplilinkConsts$AdType;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/common/adview/ApplilinkAdViewOwn.smali:1921:    invoke-virtual {v7}, Ljp/applilink/sdk/common/ApplilinkConsts$AdType;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/common/adview/ApplilinkAdViewOwn.smali:1993:    invoke-virtual {v7}, Ljp/applilink/sdk/common/ApplilinkConsts$AdType;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/common/adview/ApplilinkAdViewOwn.smali:4324:    invoke-virtual {v10}, Ljp/applilink/sdk/common/ApplilinkConsts$AdType;->getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkConsts$AdType.smali:184:.method public getType()I
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkConstsForSDK.smali:49:    invoke-virtual {v0}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType.smali:234:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkCore.smali:1016:    invoke-virtual {v1}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkCore.smali:1051:    invoke-virtual {v2}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkCore.smali:1188:    invoke-virtual {v3}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkCore.smali:1357:    invoke-virtual {v1}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkCore$10.smali:72:    invoke-virtual {v0}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/ApplilinkCore$10.smali:101:    invoke-virtual {v1}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$6.smali:78:    invoke-virtual {v0}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$6.smali:189:    invoke-virtual {v1}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$5.smali:124:    invoke-virtual {v2}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$5.smali:179:    invoke-virtual {v2}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$5.smali:238:    invoke-virtual {v2}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$5.smali:282:    invoke-virtual {v2}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/applilink/sdk/common/network/ApplilinkSession$5.smali:333:    invoke-virtual {v1}, Ljp/applilink/sdk/common/ApplilinkConstsForSDK$SdkType;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/nsd/NetworkServiceDiscovery$4.smali:130:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/nsd/NetworkServiceDiscovery$4.smali:172:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/nsd/NetworkServiceDiscovery$4.smali:244:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/nsd/NetworkServiceDiscovery$4.smali:326:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/nsd/NetworkServiceDiscovery$4.smali:425:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/nsd/NetworkServiceDiscovery$4.smali:520:    invoke-virtual {p1}, Ljavax/jmdns/ServiceEvent;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/jp/konami/peerlink/btc/BluetoothClassic$ScanThread.smali:1469:    invoke-virtual {p1}, Landroid/bluetooth/BluetoothDevice;->getType()I
output/step10/original-smali/classes3/jp/konami/android/common/Achievements.smali:804:    invoke-interface {v4}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes3/jp/konami/android/common/Achievements.smali:836:    invoke-interface {v4}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes3/jp/konami/android/common/Achievements$2.smali:141:    invoke-interface {v3}, Lcom/google/android/gms/games/achievement/Achievement;->getType()I
output/step10/original-smali/classes3/jp/konami/AdMobReward$10.smali:39:    invoke-interface {p1}, Lcom/google/android/gms/ads/rewarded/RewardItem;->getType()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/text/CharCategory.smali:734:    invoke-static {p1}, Ljava/lang/Character;->getType(C)I
output/step10/original-smali/classes3/kotlin/text/CharsKt__CharJVMKt.smali:144:    invoke-static {p0}, Ljava/lang/Character;->getType(C)I
output/step10/original-smali/classes3/kotlin/jvm/internal/CallableReference.smali:303:.method public getTypeParameters()Ljava/util/List;
output/step10/original-smali/classes3/kotlin/jvm/internal/CallableReference.smali:319:    invoke-interface {v0}, Lkotlin/reflect/KCallable;->getTypeParameters()Ljava/util/List;
output/step10/original-smali/classes3/kotlin/jvm/internal/ClassReference.smali:75:        "getTypeParameters$annotations",
output/step10/original-smali/classes3/kotlin/jvm/internal/ClassReference.smali:77:        "getTypeParameters",
output/step10/original-smali/classes3/kotlin/jvm/internal/ClassReference.smali:448:.method public static synthetic getTypeParameters$annotations()V
output/step10/original-smali/classes3/kotlin/jvm/internal/ClassReference.smali:746:.method public getTypeParameters()Ljava/util/List;
output/step10/original-smali/classes3/kotlin/jvm/internal/TypeReference.smali:204:    invoke-virtual {p1}, Lkotlin/reflect/KTypeProjection;->getType()Lkotlin/reflect/KType;
output/step10/original-smali/classes3/kotlin/jvm/internal/TypeReference.smali:231:    invoke-virtual {p1}, Lkotlin/reflect/KTypeProjection;->getType()Lkotlin/reflect/KType;
output/step10/original-smali/classes3/kotlin/reflect/TypesJVMKt.smali:484:    invoke-virtual {p0}, Ljava/lang/Class;->getTypeParameters()[Ljava/lang/reflect/TypeVariable;
output/step10/original-smali/classes3/kotlin/reflect/TypesJVMKt.smali:628:    invoke-virtual {p0}, Lkotlin/reflect/KTypeProjection;->getType()Lkotlin/reflect/KType;
output/step10/original-smali/classes3/kotlin/reflect/WildcardTypeImpl.smali:34:        "getTypeName",
output/step10/original-smali/classes3/kotlin/reflect/WildcardTypeImpl.smali:186:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/WildcardTypeImpl.smali:314:    invoke-virtual {p0}, Lkotlin/reflect/WildcardTypeImpl;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl.smali:37:        "getTypeName",
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl.smali:216:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl.smali:301:    sget-object v1, Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;->INSTANCE:Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl.smali:371:    invoke-virtual {p0}, Lkotlin/reflect/ParameterizedTypeImpl;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/KParameter.smali:34:        "getType",
output/step10/original-smali/classes3/kotlin/reflect/KParameter.smali:69:.method public abstract getType()Lkotlin/reflect/KType;
output/step10/original-smali/classes3/kotlin/reflect/GenericArrayTypeImpl.smali:24:        "getTypeName",
output/step10/original-smali/classes3/kotlin/reflect/GenericArrayTypeImpl.smali:110:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/GenericArrayTypeImpl.smali:161:    invoke-virtual {p0}, Lkotlin/reflect/GenericArrayTypeImpl;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/KCallable.smali:51:        "getTypeParameters$annotations",
output/step10/original-smali/classes3/kotlin/reflect/KCallable.smali:52:        "getTypeParameters",
output/step10/original-smali/classes3/kotlin/reflect/KCallable.smali:129:.method public abstract getTypeParameters()Ljava/util/List;
output/step10/original-smali/classes3/kotlin/reflect/KClass$DefaultImpls.smali:40:.method public static synthetic getTypeParameters$annotations()V
output/step10/original-smali/classes3/kotlin/reflect/TypeVariableImpl.smali:45:        "getTypeName",
output/step10/original-smali/classes3/kotlin/reflect/TypeVariableImpl.smali:319:.method public getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/TypeVariableImpl.smali:359:    invoke-virtual {p0}, Lkotlin/reflect/TypeVariableImpl;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:1:.class final synthetic Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:11:    value = Lkotlin/reflect/ParameterizedTypeImpl;->getTypeName()Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:41:.field public static final INSTANCE:Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:48:    new-instance v0, Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:50:    invoke-direct {v0}, Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;-><init>()V
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:52:    sput-object v0, Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;->INSTANCE:Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;
output/step10/original-smali/classes3/kotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1.smali:85:    invoke-virtual {p0, p1}, Lkotlin/reflect/ParameterizedTypeImpl$getTypeName$1$1;->invoke(Ljava/lang/reflect/Type;)Ljava/lang/String;
output/step10/original-smali/classes3/kotlin/reflect/KClass.smali:66:        "getTypeParameters$annotations",
output/step10/original-smali/classes3/kotlin/reflect/KClass.smali:68:        "getTypeParameters",
output/step10/original-smali/classes3/kotlin/reflect/KClass.smali:190:.method public abstract getTypeParameters()Ljava/util/List;
output/step10/original-smali/classes3/kotlin/reflect/KTypeProjection.smali:29:        "getType",
output/step10/original-smali/classes3/kotlin/reflect/KTypeProjection.smali:309:.method public final getType()Lkotlin/reflect/KType;
output/step10/original-smali/classes3/kotlin/reflect/KCallable$DefaultImpls.smali:34:.method public static synthetic getTypeParameters$annotations()V
output/step10/original-smali/classes3/kotlin/reflect/TypeImpl.smali:17:        "getTypeName",
output/step10/original-smali/classes3/kotlin/reflect/TypeImpl.smali:32:.method public abstract getTypeName()Ljava/lang/String;

### Pattern: attachInfo
- Matching lines: 14
output/step10/original-smali/classes2/com/google/android/gms/measurement/AppMeasurementContentProvider.smali:23:.method public attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes2/com/google/android/gms/measurement/AppMeasurementContentProvider.smali:27:    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:166:.method public attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:206:    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/com/google/android/gms/games/provider/PlayGamesInitProvider.smali:18:.method public final attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/com/google/android/gms/games/provider/PlayGamesInitProvider.smali:38:    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/com/google/android/gms/ads/MobileAdsInitProvider.smali:29:.method public attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/com/google/android/gms/ads/MobileAdsInitProvider.smali:35:    invoke-virtual {v0, p1, p2}, Lcom/google/android/gms/ads/internal/client/zzek;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/com/google/android/gms/ads/internal/client/zzek.smali:18:.method public final attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/com/google/android/gms/ads/internal/client/zzek.smali:231:    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:723:.method public attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:727:    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes3/com/google/firebase/provider/FirebaseInitProvider.smali:104:.method public attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V
output/step10/original-smali/classes3/com/google/firebase/provider/FirebaseInitProvider.smali:111:    invoke-super {p0, p1, p2}, Landroid/content/ContentProvider;->attachInfo(Landroid/content/Context;Landroid/content/pm/ProviderInfo;)V

### Pattern: notifyChange
- Matching lines: 6
output/step10/original-smali/classes/androidx/appcompat/widget/ActivityChooserModel.smali:259:    invoke-virtual {p0}, Landroidx/appcompat/widget/ActivityChooserModel;->notifyChanged()V
output/step10/original-smali/classes/androidx/appcompat/widget/ActivityChooserModel.smali:289:    invoke-virtual {p0}, Landroidx/appcompat/widget/ActivityChooserModel;->notifyChanged()V
output/step10/original-smali/classes/androidx/appcompat/widget/ActivityChooserModel.smali:1338:    invoke-virtual {p0}, Landroidx/appcompat/widget/ActivityChooserModel;->notifyChanged()V
output/step10/original-smali/classes/androidx/appcompat/widget/ActivityChooserModel.smali:1486:    invoke-virtual {p0}, Landroidx/appcompat/widget/ActivityChooserModel;->notifyChanged()V
output/step10/original-smali/classes/androidx/viewpager/widget/PagerAdapter.smali:158:    invoke-virtual {v0}, Landroid/database/DataSetObservable;->notifyChanged()V
output/step10/original-smali/classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali:408:    invoke-virtual {v0, v1, v2}, Landroid/content/ContentResolver;->notifyChange(Landroid/net/Uri;Landroid/database/ContentObserver;)V

### Pattern: grantUriPermission
- Matching lines: 6
output/step10/original-smali/classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali:174:    iget-boolean v0, p2, Landroid/content/pm/ProviderInfo;->grantUriPermissions:Z
output/step10/original-smali/classes/androidx/browser/trusted/TrustedWebActivityIntent.smali:45:.method private grantUriPermissionToProvider(Landroid/content/Context;)V
output/step10/original-smali/classes/androidx/browser/trusted/TrustedWebActivityIntent.smali:77:    invoke-virtual {p1, v2, v1, v3}, Landroid/content/Context;->grantUriPermission(Ljava/lang/String;Landroid/net/Uri;I)V
output/step10/original-smali/classes/androidx/browser/trusted/TrustedWebActivityIntent.smali:100:    invoke-direct {p0, p1}, Landroidx/browser/trusted/TrustedWebActivityIntent;->grantUriPermissionToProvider(Landroid/content/Context;)V
output/step10/original-smali/classes/androidx/browser/customtabs/TrustedWebUtils.smali:198:    invoke-virtual {p0, p3, p1, p2}, Landroid/content/Context;->grantUriPermission(Ljava/lang/String;Landroid/net/Uri;I)V
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:735:    iget-boolean v0, p2, Landroid/content/pm/ProviderInfo;->grantUriPermissions:Z

### Pattern: takePersistableUriPermission
- Matching lines: 1
output/step10/original-smali/classes3/jp/konami/ExternalStorage.smali:523:    invoke-virtual {p0, p2, v0}, Landroid/content/ContentResolver;->takePersistableUriPermission(Landroid/net/Uri;I)V

### Pattern: resolveContentProvider
- Matching lines: 9
output/step10/original-smali/classes2/com/google/android/gms/internal/measurement/zzhg.smali:219:    invoke-virtual {v0, v2, v3}, Landroid/content/pm/PackageManager;->resolveContentProvider(Ljava/lang/String;I)Landroid/content/pm/ProviderInfo;
output/step10/original-smali/classes/com/adjust/sdk/Util.smali:2519:.method public static resolveContentProvider(Landroid/content/Context;Ljava/lang/String;)Z
output/step10/original-smali/classes/com/adjust/sdk/Util.smali:2529:    invoke-virtual {p0, p1, v0}, Landroid/content/pm/PackageManager;->resolveContentProvider(Ljava/lang/String;I)Landroid/content/pm/ProviderInfo;
output/step10/original-smali/classes/com/adjust/sdk/InstallReferrerHuawei.smali:137:    invoke-static {v0, v3}, Lcom/adjust/sdk/Util;->resolveContentProvider(Landroid/content/Context;Ljava/lang/String;)Z
output/step10/original-smali/classes/com/adjust/sdk/PreinstallUtil.smali:40:    invoke-static {p0, v0}, Lcom/adjust/sdk/Util;->resolveContentProvider(Landroid/content/Context;Ljava/lang/String;)Z
output/step10/original-smali/classes/com/google/android/gms/dynamite/DynamiteModule.smali:2333:    invoke-virtual {v0, v5, v4}, Landroid/content/pm/PackageManager;->resolveContentProvider(Ljava/lang/String;I)Landroid/content/pm/ProviderInfo;
output/step10/original-smali/classes/com/android/vending/expansion/zipfile/APEZProvider.smali:169:    invoke-virtual {v2, v3, v4}, Landroid/content/pm/PackageManager;->resolveContentProvider(Ljava/lang/String;I)Landroid/content/pm/ProviderInfo;
output/step10/original-smali/classes/androidx/core/content/FileProvider.smali:514:    invoke-virtual {v1, p1, v2}, Landroid/content/pm/PackageManager;->resolveContentProvider(Ljava/lang/String;I)Landroid/content/pm/ProviderInfo;
output/step10/original-smali/classes/androidx/core/provider/FontProvider.smali:271:    invoke-virtual {p0, v0, v1}, Landroid/content/pm/PackageManager;->resolveContentProvider(Ljava/lang/String;I)Landroid/content/pm/ProviderInfo;

## B. Complete dependency class and nested-class bodies

### Class family: org/efootballrevival/bootstrap/GatewayBootLifecycle

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayBootLifecycle$1.smali
--- BEGIN SMALI ---
.class synthetic Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$1;
.super Ljava/lang/Object;
.source "GatewayBootLifecycle.java"


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x1008
    name = null
.end annotation
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayBootLifecycle$State.smali
--- BEGIN SMALI ---
.class final Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;
.super Ljava/lang/Object;
.source "GatewayBootLifecycle.java"


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x1a
    name = "State"
.end annotation


# instance fields
.field destroyed:Z

.field launched:Z

.field ready:Z

.field resumed:Z


# direct methods
.method private constructor <init>()V
    .registers 1

    .line 12
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method

.method synthetic constructor <init>(Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$1;)V
    .registers 2

    .line 12
    invoke-direct {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;-><init>()V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayBootLifecycle.smali
--- BEGIN SMALI ---
.class public final Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;
.super Ljava/lang/Object;
.source "GatewayBootLifecycle.java"


# annotations
.annotation system Ldalvik/annotation/MemberClasses;
    value = {
        Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;
    }
.end annotation


# static fields
.field private static final STATES:Ljava/util/WeakHashMap;
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "Ljava/util/WeakHashMap<",
            "Landroid/app/Activity;",
            "Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;",
            ">;"
        }
    .end annotation
.end field


# direct methods
.method static constructor <clinit>()V
    .registers 1

    .line 11
    new-instance v0, Ljava/util/WeakHashMap;

    invoke-direct {v0}, Ljava/util/WeakHashMap;-><init>()V

    sput-object v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->STATES:Ljava/util/WeakHashMap;

    return-void
.end method

.method private constructor <init>()V
    .registers 1

    .line 13
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method

.method private static launch(Landroid/app/Activity;Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;)V
    .registers 5

    .line 34
    iget-boolean v0, p1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->ready:Z

    if-eqz v0, :cond_44

    iget-boolean v0, p1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->resumed:Z

    if-eqz v0, :cond_44

    iget-boolean v0, p1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->destroyed:Z

    if-nez v0, :cond_44

    iget-boolean v0, p1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->launched:Z

    if-nez v0, :cond_44

    .line 35
    invoke-virtual {p0}, Landroid/app/Activity;->isFinishing()Z

    move-result v0

    if-nez v0, :cond_44

    invoke-virtual {p0}, Landroid/app/Activity;->isDestroyed()Z

    move-result v0

    if-nez v0, :cond_44

    invoke-virtual {p0}, Landroid/app/Activity;->hasWindowFocus()Z

    move-result v0

    if-nez v0, :cond_23

    goto :goto_44

    .line 37
    :cond_23
    :try_start_23
    new-instance v0, Landroid/content/Intent;

    invoke-direct {v0}, Landroid/content/Intent;-><init>()V

    invoke-virtual {p0}, Landroid/app/Activity;->getPackageName()Ljava/lang/String;

    move-result-object v1

    const-string v2, "com.epicgames.ue4.SplashActivity"

    invoke-virtual {v0, v1, v2}, Landroid/content/Intent;->setClassName(Ljava/lang/String;Ljava/lang/String;)Landroid/content/Intent;

    move-result-object v0

    invoke-virtual {p0, v0}, Landroid/app/Activity;->startActivity(Landroid/content/Intent;)V

    const/4 v0, 0x1

    .line 38
    iput-boolean v0, p1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->launched:Z

    .line 39
    invoke-virtual {p0}, Landroid/app/Activity;->finish()V
    :try_end_3b
    .catch Ljava/lang/RuntimeException; {:try_start_23 .. :try_end_3b} :catch_3c

    return-void

    :catch_3c
    move-exception p0

    .line 42
    const-string p1, "EFOOTBALL_GATEWAY"

    const-string v0, "Splash launch deferred"

    invoke-static {p1, v0, p0}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    :cond_44
    :goto_44
    return-void
.end method

.method public static declared-synchronized onDestroy(Landroid/app/Activity;)V
    .registers 3

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;

    monitor-enter v0

    .line 31
    :try_start_3
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->state(Landroid/app/Activity;)Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    move-result-object p0

    const/4 v1, 0x1

    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->destroyed:Z

    const/4 v1, 0x0

    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->resumed:Z
    :try_end_d
    .catchall {:try_start_3 .. :try_end_d} :catchall_f

    .line 32
    monitor-exit v0

    return-void

    :catchall_f
    move-exception p0

    :try_start_10
    monitor-exit v0
    :try_end_11
    .catchall {:try_start_10 .. :try_end_11} :catchall_f

    throw p0
.end method

.method public static declared-synchronized onPause(Landroid/app/Activity;)V
    .registers 3

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;

    monitor-enter v0

    .line 26
    :try_start_3
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->state(Landroid/app/Activity;)Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    move-result-object p0

    const/4 v1, 0x0

    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->resumed:Z
    :try_end_a
    .catchall {:try_start_3 .. :try_end_a} :catchall_c

    monitor-exit v0

    return-void

    :catchall_c
    move-exception p0

    :try_start_d
    monitor-exit v0
    :try_end_e
    .catchall {:try_start_d .. :try_end_e} :catchall_c

    throw p0
.end method

.method public static declared-synchronized onResume(Landroid/app/Activity;)V
    .registers 4

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;

    monitor-enter v0

    .line 24
    :try_start_3
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->state(Landroid/app/Activity;)Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    move-result-object v1

    const/4 v2, 0x1

    iput-boolean v2, v1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->resumed:Z

    invoke-static {p0, v1}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->launch(Landroid/app/Activity;Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;)V
    :try_end_d
    .catchall {:try_start_3 .. :try_end_d} :catchall_f

    .line 25
    monitor-exit v0

    return-void

    :catchall_f
    move-exception p0

    :try_start_10
    monitor-exit v0
    :try_end_11
    .catchall {:try_start_10 .. :try_end_11} :catchall_f

    throw p0
.end method

.method public static declared-synchronized onWindowFocusChanged(Landroid/app/Activity;Z)V
    .registers 3

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;

    monitor-enter v0

    if-eqz p1, :cond_10

    .line 28
    :try_start_5
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->state(Landroid/app/Activity;)Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    move-result-object p1

    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->launch(Landroid/app/Activity;Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;)V

    goto :goto_10

    :catchall_d
    move-exception p0

    monitor-exit v0
    :try_end_f
    .catchall {:try_start_5 .. :try_end_f} :catchall_d

    throw p0

    .line 29
    :cond_10
    :goto_10
    monitor-exit v0

    return-void
.end method

.method public static declared-synchronized ready(Landroid/app/Activity;)V
    .registers 4

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;

    monitor-enter v0

    .line 21
    :try_start_3
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->state(Landroid/app/Activity;)Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    move-result-object v1

    const/4 v2, 0x1

    iput-boolean v2, v1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;->ready:Z

    invoke-static {p0, v1}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->launch(Landroid/app/Activity;Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;)V
    :try_end_d
    .catchall {:try_start_3 .. :try_end_d} :catchall_f

    .line 22
    monitor-exit v0

    return-void

    :catchall_f
    move-exception p0

    :try_start_10
    monitor-exit v0
    :try_end_11
    .catchall {:try_start_10 .. :try_end_11} :catchall_f

    throw p0
.end method

.method private static state(Landroid/app/Activity;)Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;
    .registers 4

    .line 15
    sget-object v0, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle;->STATES:Ljava/util/WeakHashMap;

    invoke-virtual {v0, p0}, Ljava/util/WeakHashMap;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object v1

    check-cast v1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    if-nez v1, :cond_13

    .line 16
    new-instance v1, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;

    const/4 v2, 0x0

    invoke-direct {v1, v2}, Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$State;-><init>(Lorg/efootballrevival/bootstrap/GatewayBootLifecycle$1;)V

    invoke-virtual {v0, p0, v1}, Ljava/util/WeakHashMap;->put(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;

    :cond_13
    return-object v1
.end method
--- END SMALI ---

### Class family: org/efootballrevival/bootstrap/GatewayGuard

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard$1.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GatewayGuard$1;
.super Ljava/lang/Object;
.source "GatewayGuard.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/SupportFileVerifier$Sleeper;


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/GatewayGuard;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# direct methods
.method constructor <init>()V
    .registers 1

    .line 40
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public sleep(J)V
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/InterruptedException;
        }
    .end annotation

    .line 41
    invoke-static {p1, p2}, Ljava/lang/Thread;->sleep(J)V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard$2.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GatewayGuard$2;
.super Ljava/lang/Object;
.source "GatewayGuard.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GatewayGuard;->source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic val$protectedSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;)V
    .registers 2
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 124
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$2;->val$protectedSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public open(Ljava/lang/String;)Ljava/io/InputStream;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 126
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$2;->val$protectedSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    invoke-interface {v0, p1}, Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;->open(Ljava/lang/String;)Ljava/io/InputStream;

    move-result-object p1

    return-object p1
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard$3.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GatewayGuard$3;
.super Ljava/lang/Object;
.source "GatewayGuard.java"

# interfaces
.implements Ljava/lang/Runnable;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GatewayGuard;->requireQuiescent(Ljava/lang/Class;Ljava/lang/Object;Ljava/util/concurrent/ExecutorService;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# direct methods
.method constructor <init>()V
    .registers 1

    .line 237
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public run()V
    .registers 1

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard$4.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GatewayGuard$4;
.super Ljava/lang/Object;
.source "GatewayGuard.java"

# interfaces
.implements Landroid/content/DialogInterface$OnClickListener;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GatewayGuard;->showFailure(Landroid/app/Activity;Ljava/lang/Throwable;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic val$activity:Landroid/app/Activity;


# direct methods
.method constructor <init>(Landroid/app/Activity;)V
    .registers 2
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 287
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$4;->val$activity:Landroid/app/Activity;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public onClick(Landroid/content/DialogInterface;I)V
    .registers 3

    .line 287
    iget-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$4;->val$activity:Landroid/app/Activity;

    invoke-static {p1}, Lorg/efootballrevival/bootstrap/FeedbackContact;->open(Landroid/app/Activity;)V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard$5.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GatewayGuard$5;
.super Ljava/lang/Object;
.source "GatewayGuard.java"

# interfaces
.implements Landroid/content/DialogInterface$OnClickListener;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GatewayGuard;->showFailure(Landroid/app/Activity;Ljava/lang/Throwable;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic val$activity:Landroid/app/Activity;


# direct methods
.method constructor <init>(Landroid/app/Activity;)V
    .registers 2
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 286
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$5;->val$activity:Landroid/app/Activity;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public onClick(Landroid/content/DialogInterface;I)V
    .registers 3

    .line 286
    iget-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$5;->val$activity:Landroid/app/Activity;

    invoke-virtual {p1}, Landroid/app/Activity;->finish()V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard$6.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GatewayGuard$6;
.super Ljava/lang/Object;
.source "GatewayGuard.java"

# interfaces
.implements Landroid/content/DialogInterface$OnClickListener;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GatewayGuard;->showFailure(Landroid/app/Activity;Ljava/lang/Throwable;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic val$activity:Landroid/app/Activity;

.field final synthetic val$report:Ljava/lang/String;


# direct methods
.method constructor <init>(Landroid/app/Activity;Ljava/lang/String;)V
    .registers 3
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 283
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$6;->val$activity:Landroid/app/Activity;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$6;->val$report:Ljava/lang/String;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public onClick(Landroid/content/DialogInterface;I)V
    .registers 4

    .line 284
    iget-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$6;->val$activity:Landroid/app/Activity;

    const-string p2, "clipboard"

    invoke-virtual {p1, p2}, Landroid/app/Activity;->getSystemService(Ljava/lang/String;)Ljava/lang/Object;

    move-result-object p1

    check-cast p1, Landroid/content/ClipboardManager;

    const-string p2, "efootxi startup"

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$6;->val$report:Ljava/lang/String;

    invoke-static {p2, v0}, Landroid/content/ClipData;->newPlainText(Ljava/lang/CharSequence;Ljava/lang/CharSequence;)Landroid/content/ClipData;

    move-result-object p2

    invoke-virtual {p1, p2}, Landroid/content/ClipboardManager;->setPrimaryClip(Landroid/content/ClipData;)V

    .line 285
    iget-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$6;->val$activity:Landroid/app/Activity;

    const-string p2, "\u9519\u8bef\u8be6\u60c5\u5df2\u590d\u5236"

    const/4 v0, 0x1

    invoke-static {p1, p2, v0}, Landroid/widget/Toast;->makeText(Landroid/content/Context;Ljava/lang/CharSequence;I)Landroid/widget/Toast;

    move-result-object p1

    invoke-virtual {p1}, Landroid/widget/Toast;->show()V

    iget-object p1, p0, Lorg/efootballrevival/bootstrap/GatewayGuard$6;->val$activity:Landroid/app/Activity;

    invoke-virtual {p1}, Landroid/app/Activity;->finish()V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GatewayGuard.smali
--- BEGIN SMALI ---
.class public final Lorg/efootballrevival/bootstrap/GatewayGuard;
.super Ljava/lang/Object;
.source "GatewayGuard.java"


# static fields
.field private static final ASSET_SLEEPER:Lorg/efootballrevival/bootstrap/SupportFileVerifier$Sleeper;

.field private static checked:Z

.field private static manifestBytes:[B

.field private static manifestEntries:Ljava/util/List;
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "Ljava/util/List<",
            "Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;",
            ">;"
        }
    .end annotation
.end field

.field private static manifestIndex:Ljava/util/Map;
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "Ljava/util/Map<",
            "Ljava/lang/String;",
            "Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;",
            ">;"
        }
    .end annotation
.end field

.field private static protectedAssetSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;


# direct methods
.method static constructor <clinit>()V
    .registers 1

    .line 40
    new-instance v0, Lorg/efootballrevival/bootstrap/GatewayGuard$1;

    invoke-direct {v0}, Lorg/efootballrevival/bootstrap/GatewayGuard$1;-><init>()V

    sput-object v0, Lorg/efootballrevival/bootstrap/GatewayGuard;->ASSET_SLEEPER:Lorg/efootballrevival/bootstrap/SupportFileVerifier$Sleeper;

    return-void
.end method

.method private constructor <init>()V
    .registers 1

    .line 43
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method

.method private static alive(Ljava/lang/Class;Ljava/lang/Object;)Z
    .registers 4
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "(",
            "Ljava/lang/Class<",
            "*>;",
            "Ljava/lang/Object;",
            ")Z"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 216
    const-string v0, "isAlive"

    const/4 v1, 0x0

    invoke-virtual {p0, v0, v1}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object p0

    const/4 v0, 0x0

    new-array v0, v0, [Ljava/lang/Object;

    invoke-static {p0, p1, v0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0

    check-cast p0, Ljava/lang/Boolean;

    invoke-virtual {p0}, Ljava/lang/Boolean;->booleanValue()Z

    move-result p0

    return p0
.end method

.method public static declared-synchronized copyAsset(Landroid/content/Context;Ljava/lang/String;Ljava/io/File;)V
    .registers 9
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    const-string v0, "\u542f\u52a8\u652f\u6301\u6587\u4ef6\u5f02\u5e38 [target-path]\uff1a"

    const-string v1, "\u542f\u52a8\u652f\u6301\u6587\u4ef6\u5f02\u5e38 [manifest-entry]\uff1a"

    const-string v2, "\u542f\u52a8\u652f\u6301\u6587\u4ef6\u5f02\u5e38 [asset-path]\uff1a"

    const-class v3, Lorg/efootballrevival/bootstrap/GatewayGuard;

    monitor-enter v3

    if-eqz p1, :cond_7f

    .line 73
    :try_start_b
    const-string v4, "gateway-release/"

    invoke-virtual {p1, v4}, Ljava/lang/String;->startsWith(Ljava/lang/String;)Z

    move-result v4

    if-eqz v4, :cond_7f

    .line 75
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->entries(Landroid/content/Context;)Ljava/util/List;

    const/16 v2, 0x10

    .line 76
    invoke-virtual {p1, v2}, Ljava/lang/String;->substring(I)Ljava/lang/String;

    move-result-object v2

    .line 77
    sget-object v4, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestIndex:Ljava/util/Map;

    invoke-interface {v4, v2}, Ljava/util/Map;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object v4

    check-cast v4, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;

    if-eqz v4, :cond_68

    .line 79
    new-instance p1, Ljava/io/File;

    invoke-virtual {p0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v1

    const-string v5, "embedded-gateway"

    invoke-direct {p1, v1, v5}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    .line 80
    invoke-static {p1, v2}, Lorg/efootballrevival/bootstrap/SupportFileVerifier;->checkedTarget(Ljava/io/File;Ljava/lang/String;)Ljava/io/File;

    move-result-object v1

    if-eqz p2, :cond_4e

    .line 81
    invoke-virtual {v1}, Ljava/io/File;->getCanonicalFile()Ljava/io/File;

    move-result-object v2

    invoke-virtual {p2}, Ljava/io/File;->getCanonicalFile()Ljava/io/File;

    move-result-object v5

    invoke-virtual {v2, v5}, Ljava/io/File;->equals(Ljava/lang/Object;)Z

    move-result v2

    if-eqz v2, :cond_4e

    .line 83
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    move-result-object p0

    invoke-static {p1, v4, p0}, Lorg/efootballrevival/bootstrap/SupportFileVerifier;->copy(Ljava/io/File;Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;)Z
    :try_end_4c
    .catchall {:try_start_b .. :try_end_4c} :catchall_91

    .line 84
    monitor-exit v3

    return-void

    .line 82
    :cond_4e
    :try_start_4e
    new-instance p0, Ljava/io/IOException;

    new-instance p1, Ljava/lang/StringBuilder;

    invoke-direct {p1, v0}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {p1, p2}, Ljava/lang/StringBuilder;->append(Ljava/lang/Object;)Ljava/lang/StringBuilder;

    const-string p2, "\uff1b\u9884\u671f "

    invoke-virtual {p1, p2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {p1, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/Object;)Ljava/lang/StringBuilder;

    invoke-virtual {p1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p1

    invoke-direct {p0, p1}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw p0

    .line 78
    :cond_68
    new-instance p0, Ljava/io/IOException;

    new-instance p2, Ljava/lang/StringBuilder;

    invoke-direct {p2, v1}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {p2, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string p1, "\uff1b\u672a\u5217\u5165\u53d1\u5e03\u6e05\u5355\uff0c\u62d2\u7edd\u590d\u5236"

    invoke-virtual {p2, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {p2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p1

    invoke-direct {p0, p1}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw p0

    .line 74
    :cond_7f
    new-instance p0, Ljava/io/IOException;

    new-instance p2, Ljava/lang/StringBuilder;

    invoke-direct {p2, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {p2, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {p2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p1

    invoke-direct {p0, p1}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw p0

    :catchall_91
    move-exception p0

    monitor-exit v3
    :try_end_93
    .catchall {:try_start_4e .. :try_end_93} :catchall_91

    throw p0
.end method

.method static declared-synchronized currentFiles(Landroid/content/Context;)Ljava/util/Set;
    .registers 2
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "(",
            "Landroid/content/Context;",
            ")",
            "Ljava/util/Set<",
            "Ljava/lang/String;",
            ">;"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayGuard;

    monitor-enter v0

    .line 113
    :try_start_3
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->entries(Landroid/content/Context;)Ljava/util/List;

    .line 114
    sget-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestIndex:Ljava/util/Map;

    invoke-interface {p0}, Ljava/util/Map;->keySet()Ljava/util/Set;

    move-result-object p0
    :try_end_c
    .catchall {:try_start_3 .. :try_end_c} :catchall_e

    monitor-exit v0

    return-object p0

    :catchall_e
    move-exception p0

    :try_start_f
    monitor-exit v0
    :try_end_10
    .catchall {:try_start_f .. :try_end_10} :catchall_e

    throw p0
.end method

.method private static elapsedMillis(J)J
    .registers 4

    .line 134
    invoke-static {}, Ljava/lang/System;->nanoTime()J

    move-result-wide v0

    sub-long/2addr v0, p0

    const-wide/32 p0, 0xf4240

    div-long/2addr v0, p0

    return-wide v0
.end method

.method private static entries(Landroid/content/Context;)Ljava/util/List;
    .registers 11
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "(",
            "Landroid/content/Context;",
            ")",
            "Ljava/util/List<",
            "Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;",
            ">;"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 94
    sget-object v0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestEntries:Ljava/util/List;

    if-eqz v0, :cond_5

    return-object v0

    .line 95
    :cond_5
    invoke-static {}, Ljava/lang/System;->nanoTime()J

    move-result-wide v0

    .line 96
    new-instance v2, Lorg/json/JSONObject;

    new-instance v3, Ljava/lang/String;

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->readManifestBytes(Landroid/content/Context;)[B

    move-result-object p0

    sget-object v4, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-direct {v3, p0, v4}, Ljava/lang/String;-><init>([BLjava/nio/charset/Charset;)V

    invoke-direct {v2, v3}, Lorg/json/JSONObject;-><init>(Ljava/lang/String;)V

    .line 97
    const-string p0, "files"

    invoke-virtual {v2, p0}, Lorg/json/JSONObject;->getJSONArray(Ljava/lang/String;)Lorg/json/JSONArray;

    move-result-object p0

    .line 98
    new-instance v2, Ljava/util/ArrayList;

    invoke-direct {v2}, Ljava/util/ArrayList;-><init>()V

    const/4 v3, 0x0

    .line 99
    :goto_25
    invoke-virtual {p0}, Lorg/json/JSONArray;->length()I

    move-result v4

    if-ge v3, v4, :cond_4c

    .line 100
    invoke-virtual {p0, v3}, Lorg/json/JSONArray;->getJSONObject(I)Lorg/json/JSONObject;

    move-result-object v4

    .line 101
    new-instance v5, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;

    const-string v6, "path"

    invoke-virtual {v4, v6}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v6

    const-string v7, "bytes"

    invoke-virtual {v4, v7}, Lorg/json/JSONObject;->getLong(Ljava/lang/String;)J

    move-result-wide v7

    const-string v9, "sha256"

    invoke-virtual {v4, v9}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v4

    invoke-direct {v5, v6, v7, v8, v4}, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Entry;-><init>(Ljava/lang/String;JLjava/lang/String;)V

    invoke-interface {v2, v5}, Ljava/util/List;->add(Ljava/lang/Object;)Z

    add-int/lit8 v3, v3, 0x1

    goto :goto_25

    .line 103
    :cond_4c
    invoke-static {v2}, Lorg/efootballrevival/bootstrap/SupportFileVerifier;->index(Ljava/util/Collection;)Ljava/util/Map;

    move-result-object p0

    .line 104
    invoke-static {p0}, Ljava/util/Collections;->unmodifiableMap(Ljava/util/Map;)Ljava/util/Map;

    move-result-object p0

    sput-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestIndex:Ljava/util/Map;

    .line 105
    invoke-static {v2}, Ljava/util/Collections;->unmodifiableList(Ljava/util/List;)Ljava/util/List;

    move-result-object p0

    sput-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestEntries:Ljava/util/List;

    .line 106
    new-instance p0, Ljava/lang/StringBuilder;

    const-string v3, "support manifest ready; entries="

    invoke-direct {p0, v3}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-interface {v2}, Ljava/util/List;->size()I

    move-result v2

    invoke-virtual {p0, v2}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v2, "; elapsedMs="

    invoke-virtual {p0, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 107
    invoke-static {v0, v1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->elapsedMillis(J)J

    move-result-wide v0

    invoke-virtual {p0, v0, v1}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    invoke-virtual {p0}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    .line 106
    const-string v0, "EFOOTXI_GATEWAY"

    invoke-static {v0, p0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 108
    sget-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestEntries:Ljava/util/List;

    return-object p0
.end method

.method private static gatewayType()Ljava/lang/Class;
    .registers 1
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()",
            "Ljava/lang/Class<",
            "*>;"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/ClassNotFoundException;
        }
    .end annotation

    .line 206
    const-string v0, "org.efootballrevival.runtimeprobe.EmbeddedGateway"

    invoke-static {v0}, Ljava/lang/Class;->forName(Ljava/lang/String;)Ljava/lang/Class;

    move-result-object v0

    return-object v0
.end method

.method public static health()V
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    const/4 v0, 0x0

    const/4 v1, 0x0

    :goto_2
    const/4 v2, 0x4

    if-ge v1, v2, :cond_35

    .line 173
    :try_start_5
    invoke-static {}, Lorg/efootballrevival/bootstrap/GatewayGuard;->healthOnce()V
    :try_end_8
    .catch Ljava/lang/Exception; {:try_start_5 .. :try_end_8} :catch_9

    return-void

    :catch_9
    move-exception v0

    const/4 v2, 0x3

    if-ne v1, v2, :cond_e

    goto :goto_35

    .line 178
    :cond_e
    new-instance v2, Ljava/lang/StringBuilder;

    const-string v3, "gateway health check retry "

    invoke-direct {v2, v3}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    add-int/lit8 v3, v1, 0x1

    invoke-virtual {v2, v3}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v2

    const-string v4, "EFOOTXI_GATEWAY"

    invoke-static {v4, v2, v0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    const-wide/16 v4, 0xfa

    shl-long v1, v4, v1

    .line 180
    :try_start_27
    invoke-static {v1, v2}, Ljava/lang/Thread;->sleep(J)V
    :try_end_2a
    .catch Ljava/lang/InterruptedException; {:try_start_27 .. :try_end_2a} :catch_2c

    move v1, v3

    goto :goto_2

    :catch_2c
    move-exception v0

    .line 182
    invoke-static {}, Ljava/lang/Thread;->currentThread()Ljava/lang/Thread;

    move-result-object v1

    invoke-virtual {v1}, Ljava/lang/Thread;->interrupt()V

    .line 183
    throw v0

    :cond_35
    :goto_35
    if-nez v0, :cond_3e

    .line 187
    new-instance v0, Ljava/lang/IllegalStateException;

    const-string v1, "\u672c\u5730\u670d\u52a1\u5065\u5eb7\u68c0\u67e5\u5931\u8d25"

    invoke-direct {v0, v1}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    :cond_3e
    throw v0
.end method

.method private static healthOnce()V
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 191
    new-instance v0, Ljava/net/URL;

    new-instance v1, Ljava/lang/StringBuilder;

    const-string v2, "http://127.0.0.1:"

    invoke-direct {v1, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-static {}, Lorg/efootballrevival/bootstrap/GatewayGuard;->port()I

    move-result v2

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v2, "/health"

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    invoke-direct {v0, v1}, Ljava/net/URL;-><init>(Ljava/lang/String;)V

    sget-object v1, Ljava/net/Proxy;->NO_PROXY:Ljava/net/Proxy;

    invoke-virtual {v0, v1}, Ljava/net/URL;->openConnection(Ljava/net/Proxy;)Ljava/net/URLConnection;

    move-result-object v0

    check-cast v0, Ljava/net/HttpURLConnection;

    const/16 v1, 0xbb8

    .line 192
    invoke-virtual {v0, v1}, Ljava/net/HttpURLConnection;->setConnectTimeout(I)V

    const/16 v1, 0x3a98

    invoke-virtual {v0, v1}, Ljava/net/HttpURLConnection;->setReadTimeout(I)V

    const/4 v1, 0x0

    invoke-virtual {v0, v1}, Ljava/net/HttpURLConnection;->setUseCaches(Z)V

    .line 194
    :try_start_32
    invoke-virtual {v0}, Ljava/net/HttpURLConnection;->getResponseCode()I

    move-result v1

    const/16 v2, 0xc8

    if-ne v1, v2, :cond_65

    .line 195
    invoke-virtual {v0}, Ljava/net/HttpURLConnection;->getInputStream()Ljava/io/InputStream;

    move-result-object v1
    :try_end_3e
    .catchall {:try_start_32 .. :try_end_3e} :catchall_6d

    :try_start_3e
    new-instance v2, Lorg/json/JSONObject;

    new-instance v3, Ljava/lang/String;

    const/high16 v4, 0x10000

    invoke-static {v1, v4}, Lorg/efootballrevival/bootstrap/GatewayGuard;->read(Ljava/io/InputStream;I)[B

    move-result-object v4

    sget-object v5, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-direct {v3, v4, v5}, Ljava/lang/String;-><init>([BLjava/nio/charset/Charset;)V

    invoke-direct {v2, v3}, Lorg/json/JSONObject;-><init>(Ljava/lang/String;)V
    :try_end_50
    .catchall {:try_start_3e .. :try_end_50} :catchall_59

    if-eqz v1, :cond_55

    :try_start_52
    invoke-virtual {v1}, Ljava/io/InputStream;->close()V
    :try_end_55
    .catchall {:try_start_52 .. :try_end_55} :catchall_6d

    .line 196
    :cond_55
    invoke-virtual {v0}, Ljava/net/HttpURLConnection;->disconnect()V

    return-void

    :catchall_59
    move-exception v2

    if-eqz v1, :cond_64

    .line 195
    :try_start_5c
    invoke-virtual {v1}, Ljava/io/InputStream;->close()V
    :try_end_5f
    .catchall {:try_start_5c .. :try_end_5f} :catchall_60

    goto :goto_64

    :catchall_60
    move-exception v1

    :try_start_61
    invoke-virtual {v2, v1}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :cond_64
    :goto_64
    throw v2

    .line 194
    :cond_65
    new-instance v1, Ljava/lang/IllegalStateException;

    const-string v2, "\u672c\u5730\u670d\u52a1\u5065\u5eb7\u68c0\u67e5\u5931\u8d25"

    invoke-direct {v1, v2}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw v1
    :try_end_6d
    .catchall {:try_start_61 .. :try_end_6d} :catchall_6d

    :catchall_6d
    move-exception v1

    .line 196
    invoke-virtual {v0}, Ljava/net/HttpURLConnection;->disconnect()V

    throw v1
.end method

.method private static installedComponents(Landroid/content/Context;)Ljava/lang/String;
    .registers 6

    .line 292
    const-string v0, "\n"

    :try_start_2
    invoke-virtual {p0}, Landroid/content/Context;->getApplicationInfo()Landroid/content/pm/ApplicationInfo;

    move-result-object v1

    .line 293
    new-instance v2, Ljava/lang/StringBuilder;

    invoke-direct {v2}, Ljava/lang/StringBuilder;-><init>()V

    new-instance v3, Ljava/io/File;

    iget-object v4, v1, Landroid/content/pm/ApplicationInfo;->sourceDir:Ljava/lang/String;

    invoke-direct {v3, v4}, Ljava/io/File;-><init>(Ljava/lang/String;)V

    .line 294
    iget-object v4, v1, Landroid/content/pm/ApplicationInfo;->nativeLibraryDir:Ljava/lang/String;

    if-nez v4, :cond_18

    const/4 v1, 0x0

    goto :goto_20

    :cond_18
    new-instance v4, Ljava/io/File;

    iget-object v1, v1, Landroid/content/pm/ApplicationInfo;->nativeLibraryDir:Ljava/lang/String;

    invoke-direct {v4, v1}, Ljava/io/File;-><init>(Ljava/lang/String;)V

    move-object v1, v4

    .line 293
    :goto_20
    invoke-static {v3, v1}, Lorg/efootballrevival/bootstrap/StartupFingerprint;->describe(Ljava/io/File;Ljava/io/File;)Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, "sdk="

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    sget v1, Landroid/os/Build$VERSION;->SDK_INT:I

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v1, " process64="

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 295
    invoke-static {}, Landroid/os/Process;->is64Bit()Z

    move-result v1

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Z)Ljava/lang/StringBuilder;

    const-string v1, " abis="

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    sget-object v1, Landroid/os/Build;->SUPPORTED_ABIS:[Ljava/lang/String;

    .line 296
    invoke-static {v1}, Ljava/util/Arrays;->toString([Ljava/lang/Object;)Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v2, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 297
    invoke-virtual {p0}, Landroid/content/Context;->getClassLoader()Ljava/lang/ClassLoader;

    move-result-object p0

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/StartupFingerprint;->describeClassLoader(Ljava/lang/ClassLoader;)Ljava/lang/String;

    move-result-object p0

    invoke-virtual {v2, p0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0
    :try_end_5d
    .catchall {:try_start_2 .. :try_end_5d} :catchall_5e

    return-object p0

    :catchall_5e
    move-exception p0

    .line 299
    new-instance v1, Ljava/lang/StringBuilder;

    const-string v2, "\n[installed-components] unavailable="

    invoke-direct {v1, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {p0}, Ljava/lang/Object;->getClass()Ljava/lang/Class;

    move-result-object p0

    invoke-virtual {p0}, Ljava/lang/Class;->getSimpleName()Ljava/lang/String;

    move-result-object p0

    invoke-virtual {v1, p0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v1, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    return-object p0
.end method

.method private static instanceField(Ljava/lang/Class;)Ljava/lang/reflect/Field;
    .registers 2
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "(",
            "Ljava/lang/Class<",
            "*>;)",
            "Ljava/lang/reflect/Field;"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 210
    const-string v0, "instance"

    invoke-virtual {p0, v0}, Ljava/lang/Class;->getDeclaredField(Ljava/lang/String;)Ljava/lang/reflect/Field;

    move-result-object p0

    const/4 v0, 0x1

    .line 211
    invoke-virtual {p0, v0}, Ljava/lang/reflect/Field;->setAccessible(Z)V

    return-object p0
.end method

.method private static varargs invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 254
    :try_start_0
    invoke-virtual {p0, p1, p2}, Ljava/lang/reflect/Method;->invoke(Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0
    :try_end_4
    .catch Ljava/lang/reflect/InvocationTargetException; {:try_start_0 .. :try_end_4} :catch_5

    return-object p0

    :catch_5
    move-exception p0

    .line 256
    invoke-virtual {p0}, Ljava/lang/reflect/InvocationTargetException;->getCause()Ljava/lang/Throwable;

    move-result-object p1

    .line 257
    instance-of p2, p1, Ljava/lang/Exception;

    if-nez p2, :cond_16

    .line 258
    instance-of p2, p1, Ljava/lang/Error;

    if-eqz p2, :cond_15

    check-cast p1, Ljava/lang/Error;

    throw p1

    .line 259
    :cond_15
    throw p0

    .line 257
    :cond_16
    check-cast p1, Ljava/lang/Exception;

    throw p1
.end method

.method public static port()I
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 201
    invoke-static {}, Lorg/efootballrevival/bootstrap/GatewayGuard;->gatewayType()Ljava/lang/Class;

    move-result-object v0

    .line 202
    invoke-static {v0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->instanceField(Ljava/lang/Class;)Ljava/lang/reflect/Field;

    move-result-object v1

    const/4 v2, 0x0

    invoke-virtual {v1, v2}, Ljava/lang/reflect/Field;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object v1

    invoke-static {v0, v1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->port(Ljava/lang/Class;Ljava/lang/Object;)I

    move-result v0

    return v0
.end method

.method private static port(Ljava/lang/Class;Ljava/lang/Object;)I
    .registers 4
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "(",
            "Ljava/lang/Class<",
            "*>;",
            "Ljava/lang/Object;",
            ")I"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    if-eqz p1, :cond_35

    .line 247
    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->alive(Ljava/lang/Class;Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_2d

    .line 248
    const-string v0, "getListeningPort"

    const/4 v1, 0x0

    invoke-virtual {p0, v0, v1}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object p0

    const/4 v0, 0x0

    new-array v0, v0, [Ljava/lang/Object;

    invoke-static {p0, p1, v0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0

    check-cast p0, Ljava/lang/Number;

    invoke-virtual {p0}, Ljava/lang/Number;->intValue()I

    move-result p0

    const/4 p1, 0x1

    if-lt p0, p1, :cond_25

    const p1, 0xffff

    if-gt p0, p1, :cond_25

    return p0

    .line 249
    :cond_25
    new-instance p0, Ljava/lang/IllegalStateException;

    const-string p1, "\u672c\u5730\u670d\u52a1\u7aef\u53e3\u5c1a\u672a\u5c31\u7eea"

    invoke-direct {p0, p1}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p0

    .line 247
    :cond_2d
    new-instance p0, Ljava/lang/IllegalStateException;

    const-string p1, "\u672c\u5730\u670d\u52a1\u76d1\u542c\u7ebf\u7a0b\u5df2\u505c\u6b62"

    invoke-direct {p0, p1}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p0

    .line 246
    :cond_35
    new-instance p0, Ljava/lang/IllegalStateException;

    const-string p1, "\u672c\u5730\u670d\u52a1\u5c1a\u672a\u542f\u52a8"

    invoke-direct {p0, p1}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p0
.end method

.method public static declared-synchronized prepare(Landroid/content/Context;)V
    .registers 9
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    const-string v0, "support check complete; checked="

    const-class v1, Lorg/efootballrevival/bootstrap/GatewayGuard;

    monitor-enter v1

    .line 46
    :try_start_5
    sget-boolean v2, Lorg/efootballrevival/bootstrap/GatewayGuard;->checked:Z
    :try_end_7
    .catchall {:try_start_5 .. :try_end_7} :catchall_74

    if-eqz v2, :cond_b

    monitor-exit v1

    return-void

    .line 47
    :cond_b
    :try_start_b
    invoke-static {}, Ljava/lang/System;->nanoTime()J

    move-result-wide v2

    .line 48
    const-string v4, "EFOOTXI_GATEWAY"

    const-string v5, "support check begin"

    invoke-static {v4, v5}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 49
    new-instance v4, Ljava/io/File;

    invoke-virtual {p0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v5

    const-string v6, "embedded-gateway"

    invoke-direct {v4, v5, v6}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    .line 51
    new-instance v5, Ljava/io/File;

    const-string v6, "installed-release.txt"

    invoke-direct {v5, v4, v6}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    invoke-virtual {v5}, Ljava/io/File;->isFile()Z

    move-result v5
    :try_end_2c
    .catchall {:try_start_b .. :try_end_2c} :catchall_74

    if-nez v5, :cond_30

    monitor-exit v1

    return-void

    .line 52
    :cond_30
    :try_start_30
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->entries(Landroid/content/Context;)Ljava/util/List;

    move-result-object v5

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    move-result-object p0

    invoke-static {v4, v5, p0}, Lorg/efootballrevival/bootstrap/SupportFileVerifier;->verifyAll(Ljava/io/File;Ljava/util/Collection;Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;

    move-result-object p0

    const/4 v4, 0x1

    .line 53
    sput-boolean v4, Lorg/efootballrevival/bootstrap/GatewayGuard;->checked:Z

    .line 54
    const-string v4, "EFOOTXI_GATEWAY"

    new-instance v5, Ljava/lang/StringBuilder;

    invoke-direct {v5, v0}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    iget v0, p0, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;->checked:I

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v0, "; repaired="

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget v0, p0, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;->repaired:I

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v0, "; verifiedBytes="

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v6, p0, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;->verifiedBytes:J

    invoke-virtual {v5, v6, v7}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string p0, "; elapsedMs="

    invoke-virtual {v5, p0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 56
    invoke-static {v2, v3}, Lorg/efootballrevival/bootstrap/GatewayGuard;->elapsedMillis(J)J

    move-result-wide v2

    invoke-virtual {v5, v2, v3}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    invoke-virtual {v5}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    .line 54
    invoke-static {v4, p0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I
    :try_end_72
    .catchall {:try_start_30 .. :try_end_72} :catchall_74

    .line 57
    monitor-exit v1

    return-void

    :catchall_74
    move-exception p0

    :try_start_75
    monitor-exit v1
    :try_end_76
    .catchall {:try_start_75 .. :try_end_76} :catchall_74

    throw p0
.end method

.method public static declared-synchronized prepareCorpus(Landroid/content/Context;)V
    .registers 9
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    const-string v0, "startup corpus verified; checked="

    const-class v1, Lorg/efootballrevival/bootstrap/GatewayGuard;

    monitor-enter v1

    .line 61
    :try_start_5
    invoke-static {}, Ljava/lang/System;->nanoTime()J

    move-result-wide v2

    .line 62
    const-string v4, "EFOOTXI_GATEWAY"

    const-string v5, "startup corpus check begin"

    invoke-static {v4, v5}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 63
    new-instance v4, Ljava/io/File;

    invoke-virtual {p0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v5

    const-string v6, "embedded-gateway"

    invoke-direct {v4, v5, v6}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    .line 64
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->entries(Landroid/content/Context;)Ljava/util/List;

    move-result-object v5

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    move-result-object p0

    invoke-static {v4, v5, p0}, Lorg/efootballrevival/bootstrap/SupportFileVerifier;->verifyCorpus(Ljava/io/File;Ljava/util/Collection;Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;

    move-result-object p0

    .line 65
    const-string v4, "EFOOTXI_GATEWAY"

    new-instance v5, Ljava/lang/StringBuilder;

    invoke-direct {v5, v0}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    iget v0, p0, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;->checked:I

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v0, "; repaired="

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget v0, p0, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;->repaired:I

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v0, "; verifiedBytes="

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v6, p0, Lorg/efootballrevival/bootstrap/SupportFileVerifier$Result;->verifiedBytes:J

    invoke-virtual {v5, v6, v7}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string p0, "; elapsedMs="

    invoke-virtual {v5, p0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 67
    invoke-static {v2, v3}, Lorg/efootballrevival/bootstrap/GatewayGuard;->elapsedMillis(J)J

    move-result-wide v2

    invoke-virtual {v5, v2, v3}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    invoke-virtual {v5}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    .line 65
    invoke-static {v4, p0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I
    :try_end_5a
    .catchall {:try_start_5 .. :try_end_5a} :catchall_5c

    .line 68
    monitor-exit v1

    return-void

    :catchall_5c
    move-exception p0

    :try_start_5d
    monitor-exit v1
    :try_end_5e
    .catchall {:try_start_5d .. :try_end_5e} :catchall_5c

    throw p0
.end method

.method private static read(Ljava/io/InputStream;I)[B
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 264
    new-instance v0, Ljava/io/ByteArrayOutputStream;

    invoke-direct {v0}, Ljava/io/ByteArrayOutputStream;-><init>()V

    const/16 v1, 0x2000

    new-array v1, v1, [B

    .line 265
    :goto_9
    invoke-virtual {p0, v1}, Ljava/io/InputStream;->read([B)I

    move-result v2

    const/4 v3, -0x1

    if-eq v2, v3, :cond_24

    invoke-virtual {v0}, Ljava/io/ByteArrayOutputStream;->size()I

    move-result v3

    add-int/2addr v3, v2

    if-gt v3, p1, :cond_1c

    const/4 v3, 0x0

    invoke-virtual {v0, v1, v3, v2}, Ljava/io/ByteArrayOutputStream;->write([BII)V

    goto :goto_9

    :cond_1c
    new-instance p0, Ljava/lang/IllegalStateException;

    const-string p1, "Support response too large"

    invoke-direct {p0, p1}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p0

    .line 266
    :cond_24
    invoke-virtual {v0}, Ljava/io/ByteArrayOutputStream;->toByteArray()[B

    move-result-object p0

    return-object p0
.end method

.method public static declared-synchronized readManifestBytes(Landroid/content/Context;)[B
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    const-class v0, Lorg/efootballrevival/bootstrap/GatewayGuard;

    monitor-enter v0

    .line 88
    :try_start_3
    sget-object v1, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestBytes:[B

    if-nez v1, :cond_17

    const-string v1, "release-manifest.json"

    .line 89
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    move-result-object p0

    sget-object v2, Lorg/efootballrevival/bootstrap/GatewayGuard;->ASSET_SLEEPER:Lorg/efootballrevival/bootstrap/SupportFileVerifier$Sleeper;

    const/high16 v3, 0x400000

    .line 88
    invoke-static {v1, p0, v3, v2}, Lorg/efootballrevival/bootstrap/SupportFileVerifier;->readBoundedAsset(Ljava/lang/String;Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;ILorg/efootballrevival/bootstrap/SupportFileVerifier$Sleeper;)[B

    move-result-object p0

    sput-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestBytes:[B

    .line 90
    :cond_17
    sget-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->manifestBytes:[B

    invoke-virtual {p0}, [B->clone()Ljava/lang/Object;

    move-result-object p0

    check-cast p0, [B
    :try_end_1f
    .catchall {:try_start_3 .. :try_end_1f} :catchall_21

    monitor-exit v0

    return-object p0

    :catchall_21
    move-exception p0

    :try_start_22
    monitor-exit v0
    :try_end_23
    .catchall {:try_start_22 .. :try_end_23} :catchall_21

    throw p0
.end method

.method private static requireQuiescent(Ljava/lang/Class;Ljava/lang/Object;Ljava/util/concurrent/ExecutorService;)V
    .registers 6
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "(",
            "Ljava/lang/Class<",
            "*>;",
            "Ljava/lang/Object;",
            "Ljava/util/concurrent/ExecutorService;",
            ")V"
        }
    .end annotation

    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    :goto_0
    const/4 v0, 0x0

    if-eqz p0, :cond_f

    .line 222
    :try_start_3
    const-string v1, "asyncRunner"

    invoke-virtual {p0, v1}, Ljava/lang/Class;->getDeclaredField(Ljava/lang/String;)Ljava/lang/reflect/Field;

    move-result-object p0
    :try_end_9
    .catch Ljava/lang/NoSuchFieldException; {:try_start_3 .. :try_end_9} :catch_a

    goto :goto_10

    .line 221
    :catch_a
    invoke-virtual {p0}, Ljava/lang/Class;->getSuperclass()Ljava/lang/Class;

    move-result-object p0

    goto :goto_0

    :cond_f
    move-object p0, v0

    :goto_10
    if-eqz p0, :cond_71

    const/4 v1, 0x1

    .line 226
    invoke-virtual {p0, v1}, Ljava/lang/reflect/Field;->setAccessible(Z)V

    .line 227
    invoke-virtual {p0, p1}, Ljava/lang/reflect/Field;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0

    .line 228
    invoke-virtual {p0}, Ljava/lang/Object;->getClass()Ljava/lang/Class;

    move-result-object p1

    const-string v1, "getRunning"

    invoke-virtual {p1, v1, v0}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object p1

    const/4 v0, 0x0

    new-array v1, v0, [Ljava/lang/Object;

    invoke-static {p1, p0, v1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0

    check-cast p0, Ljava/util/Collection;

    .line 229
    monitor-enter p0

    .line 230
    :try_start_2e
    invoke-interface {p0}, Ljava/util/Collection;->isEmpty()Z

    move-result p1

    if-eqz p1, :cond_66

    .line 231
    monitor-exit p0
    :try_end_35
    .catchall {:try_start_2e .. :try_end_35} :catchall_6e

    .line 234
    invoke-interface {p2}, Ljava/util/concurrent/ExecutorService;->isShutdown()Z

    move-result p0

    if-nez p0, :cond_5e

    .line 237
    new-instance p0, Lorg/efootballrevival/bootstrap/GatewayGuard$3;

    invoke-direct {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard$3;-><init>()V

    invoke-interface {p2, p0}, Ljava/util/concurrent/ExecutorService;->submit(Ljava/lang/Runnable;)Ljava/util/concurrent/Future;

    move-result-object p0

    .line 238
    :try_start_44
    sget-object p1, Ljava/util/concurrent/TimeUnit;->SECONDS:Ljava/util/concurrent/TimeUnit;

    const-wide/16 v1, 0xa

    invoke-interface {p0, v1, v2, p1}, Ljava/util/concurrent/Future;->get(JLjava/util/concurrent/TimeUnit;)Ljava/lang/Object;
    :try_end_4b
    .catch Ljava/lang/InterruptedException; {:try_start_44 .. :try_end_4b} :catch_51
    .catchall {:try_start_44 .. :try_end_4b} :catchall_4f

    .line 242
    invoke-interface {p0, v0}, Ljava/util/concurrent/Future;->cancel(Z)Z

    return-void

    :catchall_4f
    move-exception p1

    goto :goto_5a

    :catch_51
    move-exception p1

    .line 240
    :try_start_52
    invoke-static {}, Ljava/lang/Thread;->currentThread()Ljava/lang/Thread;

    move-result-object p2

    invoke-virtual {p2}, Ljava/lang/Thread;->interrupt()V

    .line 241
    throw p1
    :try_end_5a
    .catchall {:try_start_52 .. :try_end_5a} :catchall_4f

    .line 242
    :goto_5a
    invoke-interface {p0, v0}, Ljava/util/concurrent/Future;->cancel(Z)Z

    throw p1

    .line 235
    :cond_5e
    new-instance p0, Ljava/lang/IllegalStateException;

    const-string p1, "\u672c\u5730\u670d\u52a1\u4e1a\u52a1\u7ebf\u7a0b\u6c60\u5df2\u505c\u6b62\uff1b\u672a\u91cd\u65b0\u521d\u59cb\u5316\u5b58\u6863\uff0c\u8bf7\u91cd\u65b0\u542f\u52a8\u5e94\u7528"

    invoke-direct {p0, p1}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p0

    .line 230
    :cond_66
    :try_start_66
    new-instance p1, Ljava/lang/IllegalStateException;

    const-string p2, "\u672c\u5730\u670d\u52a1\u76d1\u542c\u5df2\u505c\u6b62\uff0c\u4f46\u4ecd\u6709\u8fde\u63a5\u6b63\u5728\u5904\u7406\uff1b\u672a\u4e2d\u65ad\u8fde\u63a5\u6216\u4e1a\u52a1"

    invoke-direct {p1, p2}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p1

    :catchall_6e
    move-exception p1

    .line 231
    monitor-exit p0
    :try_end_70
    .catchall {:try_start_66 .. :try_end_70} :catchall_6e

    throw p1

    .line 225
    :cond_71
    new-instance p0, Ljava/lang/NoSuchFieldException;

    const-string p1, "gateway asyncRunner"

    invoke-direct {p0, p1}, Ljava/lang/NoSuchFieldException;-><init>(Ljava/lang/String;)V

    throw p0
.end method

.method public static showFailure(Landroid/app/Activity;Ljava/lang/Throwable;)V
    .registers 9

    const/4 v0, 0x0

    move-object v2, p1

    move v1, v0

    :goto_3
    const/16 v3, 0xc

    if-ge v1, v3, :cond_14

    .line 270
    invoke-virtual {v2}, Ljava/lang/Throwable;->getCause()Ljava/lang/Throwable;

    move-result-object v3

    if-eqz v3, :cond_14

    invoke-virtual {v2}, Ljava/lang/Throwable;->getCause()Ljava/lang/Throwable;

    move-result-object v2

    add-int/lit8 v1, v1, 0x1

    goto :goto_3

    .line 272
    :cond_14
    :try_start_14
    invoke-virtual {p0}, Landroid/app/Activity;->getPackageManager()Landroid/content/pm/PackageManager;

    move-result-object v1

    invoke-virtual {p0}, Landroid/app/Activity;->getPackageName()Ljava/lang/String;

    move-result-object v3

    invoke-virtual {v1, v3, v0}, Landroid/content/pm/PackageManager;->getPackageInfo(Ljava/lang/String;I)Landroid/content/pm/PackageInfo;

    move-result-object v1

    iget-object v1, v1, Landroid/content/pm/PackageInfo;->versionName:Ljava/lang/String;
    :try_end_22
    .catch Ljava/lang/Exception; {:try_start_14 .. :try_end_22} :catch_23

    goto :goto_25

    .line 273
    :catch_23
    const-string v1, ""

    .line 274
    :goto_25
    new-instance v3, Ljava/lang/StringBuilder;

    const-string v4, "efootxi "

    invoke-direct {v3, v4}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, "\nAndroid "

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    sget-object v1, Landroid/os/Build$VERSION;->RELEASE:Ljava/lang/String;

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, " / "

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    sget-object v1, Landroid/os/Build;->MANUFACTURER:Ljava/lang/String;

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, " "

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    sget-object v1, Landroid/os/Build;->MODEL:Ljava/lang/String;

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v1, "\n"

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 275
    invoke-static {p1}, Landroid/util/Log;->getStackTraceString(Ljava/lang/Throwable;)Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->installedComponents(Landroid/content/Context;)Ljava/lang/String;

    move-result-object v1

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v3}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    .line 276
    :try_start_64
    new-instance v3, Ljava/io/FileOutputStream;

    new-instance v4, Ljava/io/File;

    invoke-virtual {p0}, Landroid/app/Activity;->getFilesDir()Ljava/io/File;

    move-result-object v5

    const-string v6, "efootxi-startup-error.txt"

    invoke-direct {v4, v5, v6}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    invoke-direct {v3, v4}, Ljava/io/FileOutputStream;-><init>(Ljava/io/File;)V
    :try_end_74
    .catch Ljava/lang/Exception; {:try_start_64 .. :try_end_74} :catch_92

    :try_start_74
    sget-object v4, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-virtual {v1, v4}, Ljava/lang/String;->getBytes(Ljava/nio/charset/Charset;)[B

    move-result-object v4

    invoke-virtual {v3, v4}, Ljava/io/FileOutputStream;->write([B)V

    invoke-virtual {v3}, Ljava/io/FileOutputStream;->getFD()Ljava/io/FileDescriptor;

    move-result-object v4

    invoke-virtual {v4}, Ljava/io/FileDescriptor;->sync()V
    :try_end_84
    .catchall {:try_start_74 .. :try_end_84} :catchall_88

    :try_start_84
    invoke-virtual {v3}, Ljava/io/FileOutputStream;->close()V
    :try_end_87
    .catch Ljava/lang/Exception; {:try_start_84 .. :try_end_87} :catch_92

    goto :goto_92

    :catchall_88
    move-exception v4

    :try_start_89
    invoke-virtual {v3}, Ljava/io/FileOutputStream;->close()V
    :try_end_8c
    .catchall {:try_start_89 .. :try_end_8c} :catchall_8d

    goto :goto_91

    :catchall_8d
    move-exception v3

    :try_start_8e
    invoke-virtual {v4, v3}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :goto_91
    throw v4
    :try_end_92
    .catch Ljava/lang/Exception; {:try_start_8e .. :try_end_92} :catch_92

    .line 278
    :catch_92
    :goto_92
    const-string v3, "EFOOTXI_GATEWAY"

    const-string v4, "startup failed; save retained"

    invoke-static {v3, v4, p1}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    .line 279
    new-instance v3, Landroid/app/AlertDialog$Builder;

    invoke-direct {v3, p0}, Landroid/app/AlertDialog$Builder;-><init>(Landroid/content/Context;)V

    .line 280
    instance-of p1, p1, Ljava/lang/LinkageError;

    if-nez p1, :cond_ae

    instance-of p1, v2, Ljava/lang/LinkageError;

    if-nez p1, :cond_ae

    instance-of p1, v2, Ljava/lang/ClassNotFoundException;

    if-eqz p1, :cond_ab

    goto :goto_ae

    .line 281
    :cond_ab
    const-string p1, "\u6e38\u620f\u542f\u52a8\u5931\u8d25"

    goto :goto_b0

    :cond_ae
    :goto_ae
    const-string p1, "\u7a0b\u5e8f\u7ec4\u4ef6\u6821\u9a8c\u5931\u8d25"

    .line 279
    :goto_b0
    invoke-virtual {v3, p1}, Landroid/app/AlertDialog$Builder;->setTitle(Ljava/lang/CharSequence;)Landroid/app/AlertDialog$Builder;

    move-result-object p1

    new-instance v3, Ljava/lang/StringBuilder;

    const-string v4, "\u5df2\u6709\u5b58\u6863\u5df2\u4fdd\u7559\uff0c\u8bf7\u52ff\u6e05\u9664\u5e94\u7528\u6570\u636e\u3002\n\n"

    invoke-direct {v3, v4}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    .line 282
    invoke-virtual {v2}, Ljava/lang/Throwable;->toString()Ljava/lang/String;

    move-result-object v2

    invoke-virtual {v3, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v2, "\n\n\u8bf7\u590d\u5236\u9519\u8bef\u8be6\u60c5\uff0c\u524d\u5f80\u9891\u9053\u53cd\u9988\u3002 https://t.me/efootxi"

    invoke-virtual {v3, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v3}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v2

    invoke-virtual {p1, v2}, Landroid/app/AlertDialog$Builder;->setMessage(Ljava/lang/CharSequence;)Landroid/app/AlertDialog$Builder;

    move-result-object p1

    new-instance v2, Lorg/efootballrevival/bootstrap/GatewayGuard$6;

    invoke-direct {v2, p0, v1}, Lorg/efootballrevival/bootstrap/GatewayGuard$6;-><init>(Landroid/app/Activity;Ljava/lang/String;)V

    .line 283
    const-string v1, "\u590d\u5236\u9519\u8bef\u8be6\u60c5"

    invoke-virtual {p1, v1, v2}, Landroid/app/AlertDialog$Builder;->setPositiveButton(Ljava/lang/CharSequence;Landroid/content/DialogInterface$OnClickListener;)Landroid/app/AlertDialog$Builder;

    move-result-object p1

    new-instance v1, Lorg/efootballrevival/bootstrap/GatewayGuard$5;

    invoke-direct {v1, p0}, Lorg/efootballrevival/bootstrap/GatewayGuard$5;-><init>(Landroid/app/Activity;)V

    .line 286
    const-string v2, "\u5173\u95ed"

    invoke-virtual {p1, v2, v1}, Landroid/app/AlertDialog$Builder;->setNegativeButton(Ljava/lang/CharSequence;Landroid/content/DialogInterface$OnClickListener;)Landroid/app/AlertDialog$Builder;

    move-result-object p1

    new-instance v1, Lorg/efootballrevival/bootstrap/GatewayGuard$4;

    invoke-direct {v1, p0}, Lorg/efootballrevival/bootstrap/GatewayGuard$4;-><init>(Landroid/app/Activity;)V

    .line 287
    const-string p0, "\u53cd\u9988\u9891\u9053"

    invoke-virtual {p1, p0, v1}, Landroid/app/AlertDialog$Builder;->setNeutralButton(Ljava/lang/CharSequence;Landroid/content/DialogInterface$OnClickListener;)Landroid/app/AlertDialog$Builder;

    move-result-object p0

    invoke-virtual {p0, v0}, Landroid/app/AlertDialog$Builder;->setCancelable(Z)Landroid/app/AlertDialog$Builder;

    move-result-object p0

    invoke-virtual {p0}, Landroid/app/AlertDialog$Builder;->show()Landroid/app/AlertDialog;

    return-void
.end method

.method private static declared-synchronized source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;
    .registers 7
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    const-string v0, "authenticated asset source ready; elapsedMs="

    const-class v1, Lorg/efootballrevival/bootstrap/GatewayGuard;

    monitor-enter v1

    .line 118
    :try_start_5
    sget-object v2, Lorg/efootballrevival/bootstrap/GatewayGuard;->protectedAssetSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    if-nez v2, :cond_34

    .line 119
    invoke-static {}, Ljava/lang/System;->nanoTime()J

    move-result-wide v2

    .line 120
    const-string v4, "EFOOTXI_GATEWAY"

    const-string v5, "authenticated asset source begin"

    invoke-static {v4, v5}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 121
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/ProtectedGatewayAndroid;->source(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    move-result-object p0

    .line 124
    new-instance v4, Lorg/efootballrevival/bootstrap/GatewayGuard$2;

    invoke-direct {v4, p0}, Lorg/efootballrevival/bootstrap/GatewayGuard$2;-><init>(Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;)V

    sput-object v4, Lorg/efootballrevival/bootstrap/GatewayGuard;->protectedAssetSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;

    .line 129
    const-string p0, "EFOOTXI_GATEWAY"

    new-instance v4, Ljava/lang/StringBuilder;

    invoke-direct {v4, v0}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-static {v2, v3}, Lorg/efootballrevival/bootstrap/GatewayGuard;->elapsedMillis(J)J

    move-result-wide v2

    invoke-virtual {v4, v2, v3}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    invoke-virtual {v4}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v0

    invoke-static {p0, v0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 131
    :cond_34
    sget-object p0, Lorg/efootballrevival/bootstrap/GatewayGuard;->protectedAssetSource:Lorg/efootballrevival/bootstrap/SupportFileVerifier$AssetSource;
    :try_end_36
    .catchall {:try_start_5 .. :try_end_36} :catchall_38

    monitor-exit v1

    return-object p0

    :catchall_38
    move-exception p0

    :try_start_39
    monitor-exit v1
    :try_end_3a
    .catchall {:try_start_39 .. :try_end_3a} :catchall_38

    throw p0
.end method

.method public static start(Landroid/content/Context;)V
    .registers 8
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 138
    invoke-static {}, Lorg/efootballrevival/bootstrap/GatewayGuard;->gatewayType()Ljava/lang/Class;

    move-result-object v0

    .line 141
    monitor-enter v0

    .line 142
    :try_start_5
    invoke-static {v0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->instanceField(Ljava/lang/Class;)Ljava/lang/reflect/Field;

    move-result-object v1

    const/4 v2, 0x0

    .line 143
    invoke-virtual {v1, v2}, Ljava/lang/reflect/Field;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object v3

    if-eqz v3, :cond_72

    .line 144
    invoke-static {v0, v3}, Lorg/efootballrevival/bootstrap/GatewayGuard;->alive(Ljava/lang/Class;Ljava/lang/Object;)Z

    move-result v4

    if-nez v4, :cond_72

    .line 145
    const-string p0, "business"

    invoke-virtual {v0, p0}, Ljava/lang/Class;->getDeclaredField(Ljava/lang/String;)Ljava/lang/reflect/Field;

    move-result-object p0

    const/4 v1, 0x1

    .line 146
    invoke-virtual {p0, v1}, Ljava/lang/reflect/Field;->setAccessible(Z)V

    .line 147
    invoke-virtual {p0, v3}, Ljava/lang/reflect/Field;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0

    check-cast p0, Ljava/util/concurrent/ExecutorService;

    .line 148
    invoke-static {v0, v3, p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->requireQuiescent(Ljava/lang/Class;Ljava/lang/Object;Ljava/util/concurrent/ExecutorService;)V

    .line 149
    const-string p0, "stop"

    invoke-virtual {v0, p0, v2}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object p0

    const/4 v4, 0x0

    new-array v5, v4, [Ljava/lang/Object;

    invoke-static {p0, v3, v5}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
    :try_end_35
    .catchall {:try_start_5 .. :try_end_35} :catchall_8e

    .line 153
    :try_start_35
    const-string p0, "start"

    sget-object v5, Ljava/lang/Integer;->TYPE:Ljava/lang/Class;

    sget-object v6, Ljava/lang/Boolean;->TYPE:Ljava/lang/Class;

    filled-new-array {v5, v6}, [Ljava/lang/Class;

    move-result-object v5

    invoke-virtual {v0, p0, v5}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object p0

    const/16 v5, 0x7530

    invoke-static {v5}, Ljava/lang/Integer;->valueOf(I)Ljava/lang/Integer;

    move-result-object v5

    invoke-static {v1}, Ljava/lang/Boolean;->valueOf(Z)Ljava/lang/Boolean;

    move-result-object v1

    filled-new-array {v5, v1}, [Ljava/lang/Object;

    move-result-object v1

    invoke-static {p0, v3, v1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;

    .line 154
    invoke-static {v0, v3}, Lorg/efootballrevival/bootstrap/GatewayGuard;->port(Ljava/lang/Class;Ljava/lang/Object;)I
    :try_end_57
    .catch Ljava/lang/Exception; {:try_start_35 .. :try_end_57} :catch_60
    .catchall {:try_start_35 .. :try_end_57} :catchall_8e

    .line 160
    :try_start_57
    const-string p0, "EFOOTXI_GATEWAY"

    const-string v1, "restarted stopped gateway listener; existing business worker retained"

    invoke-static {p0, v1}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;)I

    .line 161
    monitor-exit v0
    :try_end_5f
    .catchall {:try_start_57 .. :try_end_5f} :catchall_8e

    return-void

    :catch_60
    move-exception p0

    .line 156
    :try_start_61
    const-string v1, "stop"

    invoke-virtual {v0, v1, v2}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object v1

    new-array v2, v4, [Ljava/lang/Object;

    invoke-static {v1, v3, v2}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;
    :try_end_6c
    .catch Ljava/lang/Exception; {:try_start_61 .. :try_end_6c} :catch_6d
    .catchall {:try_start_61 .. :try_end_6c} :catchall_8e

    goto :goto_71

    :catch_6d
    move-exception v1

    .line 157
    :try_start_6e
    invoke-virtual {p0, v1}, Ljava/lang/Exception;->addSuppressed(Ljava/lang/Throwable;)V

    .line 158
    :goto_71
    throw p0

    .line 163
    :cond_72
    const-string v3, "ensureStarted"

    const-class v4, Landroid/content/Context;

    filled-new-array {v4}, [Ljava/lang/Class;

    move-result-object v4

    invoke-virtual {v0, v3, v4}, Ljava/lang/Class;->getMethod(Ljava/lang/String;[Ljava/lang/Class;)Ljava/lang/reflect/Method;

    move-result-object v3

    filled-new-array {p0}, [Ljava/lang/Object;

    move-result-object p0

    invoke-static {v3, v2, p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->invoke(Ljava/lang/reflect/Method;Ljava/lang/Object;[Ljava/lang/Object;)Ljava/lang/Object;

    .line 165
    invoke-virtual {v1, v2}, Ljava/lang/reflect/Field;->get(Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object p0

    invoke-static {v0, p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->port(Ljava/lang/Class;Ljava/lang/Object;)I

    .line 166
    monitor-exit v0

    return-void

    :catchall_8e
    move-exception p0

    monitor-exit v0
    :try_end_90
    .catchall {:try_start_6e .. :try_end_90} :catchall_8e

    throw p0
.end method
--- END SMALI ---

### Class family: org/efootballrevival/bootstrap/ResourceBootstrap

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda0.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda0;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Lorg/efootballrevival/bootstrap/InstallFootprint$Allocation;


# direct methods
.method public synthetic constructor <init>()V
    .registers 1

    .line 0
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public final read(Ljava/nio/file/Path;)Lorg/efootballrevival/bootstrap/InstallFootprint$Blocks;
    .registers 2

    .line 0
    invoke-static {p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->lambda$reportStorage$0(Ljava/nio/file/Path;)Lorg/efootballrevival/bootstrap/InstallFootprint$Blocks;

    move-result-object p1

    return-object p1
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda1.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda1;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/lang/Runnable;


# instance fields
.field public final synthetic f$0:Landroid/content/Context;


# direct methods
.method public synthetic constructor <init>(Landroid/content/Context;)V
    .registers 2

    .line 0
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda1;->f$0:Landroid/content/Context;

    return-void
.end method


# virtual methods
.method public final run()V
    .registers 2

    .line 0
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda1;->f$0:Landroid/content/Context;

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->lambda$reportStorage$1(Landroid/content/Context;)V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$1.smali
--- BEGIN SMALI ---
.class synthetic Lorg/efootballrevival/bootstrap/ResourceBootstrap$1;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x1008
    name = null
.end annotation
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$1.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$1;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Ljava/util/concurrent/ThreadFactory;


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;)V
    .registers 2
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010
        }
        names = {
            null
        }
    .end annotation

    .line 160
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$1;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public newThread(Ljava/lang/Runnable;)Ljava/lang/Thread;
    .registers 4

    .line 161
    new-instance v0, Ljava/lang/Thread;

    const-string v1, "efootxi-resource-worker"

    invoke-direct {v0, p1, v1}, Ljava/lang/Thread;-><init>(Ljava/lang/Runnable;Ljava/lang/String;)V

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$$ExternalSyntheticLambda0.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$$ExternalSyntheticLambda0;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Allocation;


# direct methods
.method public synthetic constructor <init>()V
    .registers 1

    .line 0
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public final exclusiveBytes(Ljava/io/File;)J
    .registers 4

    .line 0
    invoke-static {p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->lambda$run$0(Ljava/io/File;)J

    move-result-wide v0

    return-wide v0
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/UpdateChannel$InstallationManifest;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->run()V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field private shared:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

.field final synthetic this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;)V
    .registers 2
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010
        }
        names = {
            null
        }
    .end annotation

    .line 277
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public derive(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 280
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-static {v0, p1}, Lorg/efootballrevival/bootstrap/PatchProfiles;->sharedManifest(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p1

    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;->shared:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    return-object p1
.end method

.method public overlaysReady()Z
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 284
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iget-object v1, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v1, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;->shared:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/PatchProfiles;->isReady(Landroid/content/Context;Ljava/lang/String;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)Z

    move-result v0

    return v0
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$CommitAction;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->run()V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

.field final synthetic val$finalChannel:Lorg/efootballrevival/bootstrap/UpdateChannel;

.field final synthetic val$finalEntries:Ljava/util/List;

.field final synthetic val$finalSelection:Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Ljava/util/List;Lorg/efootballrevival/bootstrap/UpdateChannel;)V
    .registers 5
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010,
            0x1010,
            0x1010,
            0x1010
        }
        names = {
            null,
            null,
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 325
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalSelection:Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    iput-object p3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalEntries:Ljava/util/List;

    iput-object p4, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalChannel:Lorg/efootballrevival/bootstrap/UpdateChannel;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public run()V
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 327
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v0

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalSelection:Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    iget-object v1, v1, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-wide v1, v1, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->versionCode:J

    iget-object v3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalEntries:Ljava/util/List;

    invoke-static {v0, v1, v2, v3}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->activate(Ljava/io/File;JLjava/util/Collection;)V

    .line 328
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalSelection:Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    iget-object v1, v1, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->this$1:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    iget-object v2, v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v2, v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->activateHotUpdate(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V
    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$700(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V

    .line 329
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalChannel:Lorg/efootballrevival/bootstrap/UpdateChannel;

    if-eqz v0, :cond_2d

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;->val$finalSelection:Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    invoke-virtual {v0, v1}, Lorg/efootballrevival/bootstrap/UpdateChannel;->commitInstalled(Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;)V

    :cond_2d
    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Ljava/lang/Runnable;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->startResources(Landroid/content/Context;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

.field final synthetic val$context:Landroid/content/Context;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Landroid/content/Context;)V
    .registers 3
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010,
            0x1010
        }
        names = {
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 247
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method

.method static synthetic lambda$run$0(Ljava/io/File;)J
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 348
    :try_start_0
    invoke-virtual {p0}, Ljava/io/File;->getAbsolutePath()Ljava/lang/String;

    move-result-object p0

    invoke-static {p0}, Landroid/system/Os;->lstat(Ljava/lang/String;)Landroid/system/StructStat;

    move-result-object p0

    .line 349
    iget-wide v0, p0, Landroid/system/StructStat;->st_nlink:J

    const-wide/16 v2, 0x1

    cmp-long v0, v0, v2

    if-nez v0, :cond_16

    iget-wide v0, p0, Landroid/system/StructStat;->st_blocks:J
    :try_end_12
    .catch Landroid/system/ErrnoException; {:try_start_0 .. :try_end_12} :catch_19

    const-wide/16 v2, 0x200

    mul-long/2addr v0, v2

    return-wide v0

    :cond_16
    const-wide/16 v0, 0x0

    return-wide v0

    :catch_19
    move-exception p0

    .line 351
    new-instance v0, Ljava/io/IOException;

    const-string v1, "\u65e0\u6cd5\u8bfb\u53d6\u5360\u7528\u5757\u6570"

    invoke-direct {v0, v1, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v0
.end method


# virtual methods
.method public run()V
    .registers 26

    move-object/from16 v1, p0

    .line 250
    const-string v2, "Resource lock close"

    const-string v3, "EFOOTXI_HOT_UPDATE"

    const/4 v4, 0x0

    .line 255
    :try_start_7
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v0

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->recover(Ljava/io/File;)V

    .line 256
    new-instance v0, Lorg/json/JSONObject;

    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    const-string v7, "resource-bootstrap/config.json"

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAsset(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;
    invoke-static {v6, v7}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$100(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;

    move-result-object v6

    invoke-direct {v0, v6}, Lorg/json/JSONObject;-><init>(Ljava/lang/String;)V

    .line 257
    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/UpdateChannel;->allowTestRepository(Lorg/json/JSONObject;)Z

    move-result v7

    iput-boolean v7, v6, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->allowTestRepository:Z

    .line 258
    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v7, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->allowTestRepository:Z

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadManifest(Landroid/content/Context;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    invoke-static {v6, v7}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$200(Landroid/content/Context;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object v9

    .line 259
    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v6}, Landroid/content/Context;->getPackageManager()Landroid/content/pm/PackageManager;

    move-result-object v6

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v7}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v7

    invoke-virtual {v6, v7, v4}, Landroid/content/pm/PackageManager;->getPackageInfo(Ljava/lang/String;I)Landroid/content/pm/PackageInfo;

    move-result-object v6

    .line 260
    iget-object v7, v9, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->packageName:Ljava/lang/String;

    iget-object v8, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v8}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v8

    invoke-virtual {v7, v8}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v7

    if-eqz v7, :cond_353

    iget-wide v7, v9, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->versionCode:J

    invoke-virtual {v6}, Landroid/content/pm/PackageInfo;->getLongVersionCode()J

    move-result-wide v10

    cmp-long v6, v7, v10

    if-nez v6, :cond_353

    .line 262
    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/UpdateChannel;->requireEncryptedResources(Lorg/json/JSONObject;)Z

    move-result v7

    iput-boolean v7, v6, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    .line 263
    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v7, "bundledResourcePacks"

    invoke-virtual {v0, v7, v4}, Lorg/json/JSONObject;->optBoolean(Ljava/lang/String;Z)Z

    move-result v7

    iput-boolean v7, v6, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->bundledResourcePacks:Z

    .line 264
    const-string v6, "testLocalResources"

    invoke-virtual {v0, v6, v4}, Lorg/json/JSONObject;->optBoolean(Ljava/lang/String;Z)Z

    move-result v6

    .line 265
    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v7, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    invoke-virtual {v9, v7}, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->requireEncrypted(Z)V

    .line 266
    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v8, "versionName"

    invoke-virtual {v0, v8}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v8

    iput-object v8, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->versionName:Ljava/lang/String;

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v8, "buildRevision"

    invoke-virtual {v0, v8}, Lorg/json/JSONObject;->getLong(Ljava/lang/String;)J

    move-result-wide v10

    iput-wide v10, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    .line 267
    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v8, v9, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->resourceVersion:Ljava/lang/String;

    iput-object v8, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;
    :try_end_90
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_7 .. :try_end_90} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_7 .. :try_end_90} :catch_360
    .catchall {:try_start_7 .. :try_end_90} :catchall_35b

    .line 268
    :try_start_90
    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v8, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-wide v10, v8, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    invoke-static {v7, v10, v11}, Lorg/efootballrevival/bootstrap/ApkUpdater;->cleanupInstalled(Landroid/content/Context;J)V
    :try_end_99
    .catch Ljava/io/IOException; {:try_start_90 .. :try_end_99} :catch_99
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_90 .. :try_end_99} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_90 .. :try_end_99} :catch_360
    .catchall {:try_start_90 .. :try_end_99} :catchall_35b

    .line 270
    :catch_99
    :try_start_99
    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v8, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->hasInternet(Landroid/content/Context;)Z
    invoke-static {v8}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$300(Landroid/content/Context;)Z

    move-result v8

    iput-boolean v8, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z
    :try_end_a3
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_99 .. :try_end_a3} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_99 .. :try_end_a3} :catch_360
    .catchall {:try_start_99 .. :try_end_a3} :catchall_35b

    .line 271
    const-string v7, "baseUrl"

    if-eqz v6, :cond_b7

    .line 274
    :try_start_a7
    new-instance v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    invoke-virtual {v0, v7}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v10

    const/4 v11, 0x0

    const-wide/16 v12, 0x0

    invoke-direct/range {v8 .. v13}, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;-><init>(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;Lorg/json/JSONObject;J)V

    const/4 v6, 0x0

    const/4 v10, 0x0

    goto/16 :goto_140

    .line 276
    :cond_b7
    new-instance v10, Lorg/efootballrevival/bootstrap/UpdateChannel;

    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v6}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v11

    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v6}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v12

    iget-wide v13, v9, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->versionCode:J

    const-string v6, "channelUrl"

    .line 277
    invoke-virtual {v0, v6}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v15

    new-instance v6, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;

    invoke-direct {v6, v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$1;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;)V

    move-object/from16 v16, v6

    invoke-direct/range {v10 .. v16}, Lorg/efootballrevival/bootstrap/UpdateChannel;-><init>(Ljava/io/File;Ljava/lang/String;JLjava/lang/String;Lorg/efootballrevival/bootstrap/UpdateChannel$InstallationManifest;)V

    .line 287
    iget-object v6, v9, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->packs:Ljava/util/List;

    invoke-interface {v6}, Ljava/util/List;->iterator()Ljava/util/Iterator;

    move-result-object v6

    :cond_dd
    invoke-interface {v6}, Ljava/util/Iterator;->hasNext()Z

    move-result v8

    if-eqz v8, :cond_f6

    invoke-interface {v6}, Ljava/util/Iterator;->next()Ljava/lang/Object;

    move-result-object v8

    check-cast v8, Lorg/efootballrevival/bootstrap/ResourceInstaller$Pack;

    iget-boolean v8, v8, Lorg/efootballrevival/bootstrap/ResourceInstaller$Pack;->installedOnly:Z

    if-eqz v8, :cond_dd

    .line 288
    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadInstalledSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    invoke-static {v6}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$400(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object v6

    invoke-virtual {v10, v6}, Lorg/efootballrevival/bootstrap/UpdateChannel;->reuseInstalled(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)Lorg/efootballrevival/bootstrap/UpdateChannel;

    .line 291
    :cond_f6
    invoke-virtual {v0, v7}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v10, v9, v6}, Lorg/efootballrevival/bootstrap/UpdateChannel;->installedSelection(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    move-result-object v6
    :try_end_fe
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_a7 .. :try_end_fe} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_a7 .. :try_end_fe} :catch_360
    .catchall {:try_start_a7 .. :try_end_fe} :catchall_35b

    .line 292
    :try_start_fe
    iget-object v8, v6, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v11, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v11, v11, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    invoke-virtual {v8, v11}, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->requireEncrypted(Z)V

    .line 293
    iget-object v8, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v11, v8, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    if-eqz v11, :cond_110

    sget-object v11, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    goto :goto_112

    :cond_110
    sget-object v11, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->DISCONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    :goto_112
    iput-object v11, v8, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    .line 294
    iget-object v8, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v8, v8, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    if-eqz v8, :cond_127

    iget-object v11, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v12, "\u68c0\u67e5\u66f4\u65b0"

    const-string v13, "\u6b63\u5728\u68c0\u67e5\u662f\u5426\u6709\u65b0\u8d44\u6e90"

    const-wide/16 v14, 0x0

    const-wide/16 v16, 0x0

    invoke-virtual/range {v11 .. v17}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->progress(Ljava/lang/String;Ljava/lang/String;JJ)V

    .line 295
    :cond_127
    invoke-virtual {v0, v7}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v0

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v7, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    invoke-virtual {v10, v9, v0, v7}, Lorg/efootballrevival/bootstrap/UpdateChannel;->resolve(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;Z)Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;

    move-result-object v8
    :try_end_133
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_fe .. :try_end_133} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_fe .. :try_end_133} :catch_350
    .catchall {:try_start_fe .. :try_end_133} :catchall_35b

    .line 296
    :try_start_133
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifestVerifiedOnline:Z

    if-eqz v7, :cond_13c

    .line 297
    sget-object v7, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->CONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    goto :goto_13e

    :cond_13c
    sget-object v7, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->DISCONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    :goto_13e
    iput-object v7, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    .line 299
    :goto_140
    iget-object v0, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v7, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    invoke-virtual {v0, v7}, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->requireEncrypted(Z)V

    .line 300
    iget-object v0, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    invoke-static {v9, v0}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->checkSelection(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)V

    .line 301
    iget-object v0, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    const-string v7, "Download/efootxi-update/dt500_mobile_all.cpk"

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->hasEntry(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Z
    invoke-static {v0, v7}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$500(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Z

    move-result v0

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/HotUpdateAudio;->checkCompatible(Z)V

    .line 302
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v7, v7, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->resourceVersion:Ljava/lang/String;

    iput-object v7, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;

    .line 303
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0, v8}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->newerApk(Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;)Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    move-result-object v7

    iput-object v7, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    .line 304
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v7, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    if-eqz v7, :cond_182

    iget-object v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->notice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    if-eqz v7, :cond_182

    iget-object v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->notice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    iget-wide v11, v7, Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;->buildRevision:J

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-wide v13, v7, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    cmp-long v7, v11, v13

    if-lez v7, :cond_182

    .line 305
    iget-object v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->notice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    goto :goto_183

    :cond_182
    const/4 v7, 0x0

    :goto_183
    iput-object v7, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->releaseNotice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    .line 306
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v9, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    .line 307
    invoke-static {v0, v7, v9}, Lorg/efootballrevival/bootstrap/PatchProfiles;->activeManifest(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object v0

    iget-object v15, v0, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->entries:Ljava/util/List;

    .line 308
    new-instance v11, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;

    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v12

    iget-object v13, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    .line 309
    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadManagedHistory(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;
    invoke-static {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$600(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;

    move-result-object v14

    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    iget-object v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    move-object/from16 v16, v0

    move-object/from16 v17, v7

    invoke-direct/range {v11 .. v17}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;-><init>(Ljava/io/File;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;Ljava/util/List;Ljava/lang/String;Lorg/efootballrevival/bootstrap/ResourceInstaller$Listener;)V
    :try_end_1b0
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_133 .. :try_end_1b0} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_133 .. :try_end_1b0} :catch_34d
    .catchall {:try_start_133 .. :try_end_1b0} :catchall_35b

    .line 310
    :try_start_1b0
    invoke-virtual {v11}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->reuseLocal()Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Reuse;

    move-result-object v0

    .line 311
    invoke-virtual {v11}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->preparedRoot()Ljava/io/File;

    move-result-object v7

    .line 312
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v12, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-boolean v13, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    invoke-virtual {v9, v12, v8, v13, v7}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->createInstaller(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;ZLjava/io/File;)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object v12

    iput-object v12, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    .line 313
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v9, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    if-eqz v9, :cond_1d1

    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v9, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    invoke-virtual {v9}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->requestPause()V

    .line 314
    :cond_1d1
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v9, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    invoke-virtual {v9}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->install()V

    .line 315
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v12, 0x1

    iput-boolean v12, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->preparingProfile:Z

    .line 316
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v9, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    if-nez v9, :cond_342

    .line 317
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v17, "\u51c6\u5907\u8865\u4e01"

    iget-object v13, v9, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    const-wide/16 v19, 0x0

    const-wide/16 v21, 0x0

    move-object/from16 v16, v9

    move-object/from16 v18, v13

    invoke-virtual/range {v16 .. v22}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->progress(Ljava/lang/String;Ljava/lang/String;JJ)V

    .line 318
    iget-object v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v13, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v13, v13, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    iget-object v14, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v14, v14, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    iget-object v5, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    .line 319
    invoke-static {v4}, Lorg/efootballrevival/bootstrap/ProtectedGatewayAndroid;->resourceKeyProvider(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$KeyProvider;

    move-result-object v21

    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v4, v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    iget-object v12, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    move/from16 v22, v4

    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    .line 320
    invoke-virtual {v12, v4}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->bundledPackSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;

    move-result-object v23

    iget-object v4, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-object/from16 v24, v4

    move-object/from16 v20, v5

    move-object/from16 v17, v7

    move-object/from16 v16, v9

    move-object/from16 v18, v13

    move/from16 v19, v14

    .line 318
    invoke-static/range {v16 .. v24}, Lorg/efootballrevival/bootstrap/PatchProfiles;->installAt(Landroid/content/Context;Ljava/io/File;Ljava/lang/String;ZLorg/efootballrevival/bootstrap/ResourceInstaller$Listener;Lorg/efootballrevival/bootstrap/ResourceInstaller$KeyProvider;ZLorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)V

    if-eqz v10, :cond_22e

    .line 321
    invoke-virtual {v10}, Lorg/efootballrevival/bootstrap/UpdateChannel;->installedReceiptPath()Ljava/lang/String;

    move-result-object v4

    invoke-virtual {v11, v4}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->protectChannelReceipt(Ljava/lang/String;)V

    .line 325
    :cond_22e
    new-instance v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;

    invoke-direct {v4, v1, v8, v15, v10}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$2;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Ljava/util/List;Lorg/efootballrevival/bootstrap/UpdateChannel;)V

    invoke-virtual {v11, v4}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->commit(Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$CommitAction;)V

    .line 332
    new-instance v4, Ljava/lang/StringBuilder;

    invoke-direct {v4}, Ljava/lang/StringBuilder;-><init>()V

    const-string v5, "Resource installation complete; revision="

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v12, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->revision:J

    invoke-virtual {v4, v12, v13}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v5, " version="

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-object v5, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v5, v5, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v5, " resourceConnection="

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-object v5, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v5, v5, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/Object;)Ljava/lang/StringBuilder;

    const-string v5, " packResponses="

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-object v5, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v5, v5, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    .line 334
    invoke-virtual {v5}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->packResponses()J

    move-result-wide v12

    invoke-virtual {v4, v12, v13}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v5, " packBytes="

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-object v5, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v5, v5, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    .line 335
    invoke-virtual {v5}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->packBytes()J

    move-result-wide v12

    invoke-virtual {v4, v12, v13}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v5, " localReuseBytes="

    invoke-virtual {v4, v5}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v12, v0, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Reuse;->bytes:J

    invoke-virtual {v4, v12, v13}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    invoke-virtual {v4}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v0

    .line 332
    invoke-static {v3, v0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 336
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v4, 0x1

    iput-boolean v4, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z
    :try_end_293
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_1b0 .. :try_end_293} :catch_34b
    .catch Ljava/lang/Exception; {:try_start_1b0 .. :try_end_293} :catch_348
    .catchall {:try_start_1b0 .. :try_end_293} :catchall_3a5

    .line 339
    :try_start_293
    new-instance v0, Ljava/io/File;

    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v4}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v4

    const-string v5, "embedded-gateway/livedata"

    invoke-direct {v0, v4, v5}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    invoke-virtual {v0}, Ljava/io/File;->isDirectory()Z

    move-result v0
    :try_end_2a4
    .catch Ljava/io/IOException; {:try_start_293 .. :try_end_2a4} :catch_31d
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_293 .. :try_end_2a4} :catch_34b
    .catch Ljava/lang/Exception; {:try_start_293 .. :try_end_2a4} :catch_348
    .catchall {:try_start_293 .. :try_end_2a4} :catchall_3a5

    if-eqz v0, :cond_2b5

    .line 340
    :try_start_2a6
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->currentFiles(Landroid/content/Context;)Ljava/util/Set;

    move-result-object v5
    :try_end_2ac
    .catch Ljava/lang/Exception; {:try_start_2a6 .. :try_end_2ac} :catch_2ad
    .catch Ljava/io/IOException; {:try_start_2a6 .. :try_end_2ac} :catch_31d
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_2a6 .. :try_end_2ac} :catch_34b
    .catchall {:try_start_2a6 .. :try_end_2ac} :catchall_3a5

    goto :goto_2b6

    :catch_2ad
    move-exception v0

    .line 342
    :try_start_2ae
    const-string v4, "EFOOTXI_GATEWAY"

    const-string v5, "Gateway cleanup deferred until manifest is available"

    invoke-static {v4, v5, v0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    :cond_2b5
    const/4 v5, 0x0

    .line 345
    :goto_2b6
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v4, v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    iget-object v7, v8, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    invoke-static {v0, v4, v7}, Lorg/efootballrevival/bootstrap/PatchProfiles;->releaseDuplicateCache(Landroid/content/Context;Ljava/lang/String;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)V

    .line 346
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$$ExternalSyntheticLambda0;

    invoke-direct {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2$$ExternalSyntheticLambda0;-><init>()V

    invoke-virtual {v11, v0, v5}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->cleanup(Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Allocation;Ljava/util/Set;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Cleanup;

    move-result-object v0

    if-nez v10, :cond_2ce

    const/4 v4, 0x0

    goto :goto_2d2

    .line 354
    :cond_2ce
    invoke-virtual {v10}, Lorg/efootballrevival/bootstrap/UpdateChannel;->cleanupSupersededManifests()I

    move-result v4

    .line 355
    :goto_2d2
    new-instance v5, Ljava/lang/StringBuilder;

    invoke-direct {v5}, Ljava/lang/StringBuilder;-><init>()V

    const-string v7, "Post-COMMITTED cleanup files="

    invoke-virtual {v5, v7}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget v7, v0, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Cleanup;->files:I

    invoke-virtual {v5, v7}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v7, " supersededManifests="

    invoke-virtual {v5, v7}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v5, v4}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v4, " logicalBytes="

    invoke-virtual {v5, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v9, v0, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Cleanup;->bytes:J

    invoke-virtual {v5, v9, v10}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v4, " unlinkedAllocatedBytes="

    invoke-virtual {v5, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v9, v0, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Cleanup;->allocatedBytes:J

    invoke-virtual {v5, v9, v10}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v4, " unmeasuredFiles="

    invoke-virtual {v5, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget v4, v0, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Cleanup;->unmeasuredFiles:I

    invoke-virtual {v5, v4}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    const-string v4, " retained="

    invoke-virtual {v5, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$Cleanup;->retained:Ljava/util/List;

    .line 358
    invoke-interface {v0}, Ljava/util/List;->size()I

    move-result v0

    invoke-virtual {v5, v0}, Ljava/lang/StringBuilder;->append(I)Ljava/lang/StringBuilder;

    invoke-virtual {v5}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v0

    .line 355
    invoke-static {v3, v0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I
    :try_end_31c
    .catch Ljava/io/IOException; {:try_start_2ae .. :try_end_31c} :catch_31d
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_2ae .. :try_end_31c} :catch_34b
    .catch Ljava/lang/Exception; {:try_start_2ae .. :try_end_31c} :catch_348
    .catchall {:try_start_2ae .. :try_end_31c} :catchall_3a5

    goto :goto_323

    :catch_31d
    move-exception v0

    .line 361
    :try_start_31e
    const-string v4, "Post-commit cleanup pending"

    invoke-static {v3, v4, v0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    .line 363
    :goto_323
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->readyState()Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v4
    :try_end_329
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_31e .. :try_end_329} :catch_34b
    .catch Ljava/lang/Exception; {:try_start_31e .. :try_end_329} :catch_348
    .catchall {:try_start_31e .. :try_end_329} :catchall_3a5

    .line 380
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    sget-object v5, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    if-ne v0, v5, :cond_337

    .line 381
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    sget-object v5, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->DISCONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    .line 382
    :cond_337
    :try_start_337
    invoke-virtual {v11}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->close()V
    :try_end_33a
    .catch Ljava/io/IOException; {:try_start_337 .. :try_end_33a} :catch_33c

    goto/16 :goto_3d2

    :catch_33c
    move-exception v0

    .line 383
    invoke-static {v3, v2, v0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    goto/16 :goto_3d2

    .line 316
    :cond_342
    :try_start_342
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException;

    invoke-direct {v0}, Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException;-><init>()V

    throw v0
    :try_end_348
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_342 .. :try_end_348} :catch_34b
    .catch Ljava/lang/Exception; {:try_start_342 .. :try_end_348} :catch_348
    .catchall {:try_start_342 .. :try_end_348} :catchall_3a5

    :catch_348
    move-exception v0

    move-object v5, v6

    goto :goto_364

    :catch_34b
    move-object v5, v11

    goto :goto_3aa

    :catch_34d
    move-exception v0

    move-object v5, v6

    goto :goto_363

    :catch_350
    move-exception v0

    move-object v5, v6

    goto :goto_362

    .line 261
    :cond_353
    :try_start_353
    new-instance v0, Ljava/io/IOException;

    const-string v4, "\u5b89\u88c5\u5305\u4e0e\u8d44\u6e90\u7248\u672c\u4e0d\u4e00\u81f4"

    invoke-direct {v0, v4}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v0
    :try_end_35b
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_353 .. :try_end_35b} :catch_3a9
    .catch Ljava/lang/Exception; {:try_start_353 .. :try_end_35b} :catch_360
    .catchall {:try_start_353 .. :try_end_35b} :catchall_35b

    :catchall_35b
    move-exception v0

    move-object v4, v0

    const/4 v5, 0x0

    goto/16 :goto_3df

    :catch_360
    move-exception v0

    const/4 v5, 0x0

    :goto_362
    const/4 v8, 0x0

    :goto_363
    const/4 v11, 0x0

    .line 370
    :goto_364
    :try_start_364
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->deactivate()V

    .line 371
    invoke-static {}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->deactivate()V

    .line 373
    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v4, v6, v5, v8}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->previousResourcesUsable(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;)Z

    move-result v4

    if-eqz v4, :cond_385

    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->val$context:Landroid/content/Context;

    invoke-virtual {v4, v6, v5, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->fallBackToInstalled(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Ljava/lang/Exception;)Z

    move-result v4

    if-eqz v4, :cond_385

    .line 374
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->readyState()Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    goto :goto_390

    .line 376
    :cond_385
    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v5, 0x0

    iput-boolean v5, v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    .line 377
    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v4, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->failure(Ljava/lang/Exception;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0
    :try_end_390
    .catchall {:try_start_364 .. :try_end_390} :catchall_3a5

    :goto_390
    move-object v4, v0

    .line 380
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    sget-object v5, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    if-ne v0, v5, :cond_39f

    .line 381
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    sget-object v5, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->DISCONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    :cond_39f
    if-eqz v11, :cond_3d2

    .line 382
    :try_start_3a1
    invoke-virtual {v11}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->close()V
    :try_end_3a4
    .catch Ljava/io/IOException; {:try_start_3a1 .. :try_end_3a4} :catch_33c

    goto :goto_3d2

    :catchall_3a5
    move-exception v0

    move-object v4, v0

    move-object v5, v11

    goto :goto_3df

    :catch_3a9
    const/4 v5, 0x0

    .line 365
    :goto_3aa
    :try_start_3aa
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->deactivate()V

    .line 366
    invoke-static {}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->deactivate()V

    .line 367
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v4, 0x0

    iput-boolean v4, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    .line 368
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v4, "\u5df2\u6682\u505c"

    const-string v6, "\u5df2\u5b8c\u6210\u7684\u5185\u5bb9\u4f1a\u4fdd\u7559\uff0c\u7ee7\u7eed\u65f6\u4ece\u65ad\u70b9\u6062\u590d"

    invoke-virtual {v0, v4, v6}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pausedState(Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v4
    :try_end_3bf
    .catchall {:try_start_3aa .. :try_end_3bf} :catchall_3dd

    .line 380
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    sget-object v6, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    if-ne v0, v6, :cond_3cd

    .line 381
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    sget-object v6, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->DISCONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v6, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    :cond_3cd
    if-eqz v5, :cond_3d2

    .line 382
    :try_start_3cf
    invoke-virtual {v5}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->close()V
    :try_end_3d2
    .catch Ljava/io/IOException; {:try_start_3cf .. :try_end_3d2} :catch_33c

    .line 385
    :cond_3d2
    :goto_3d2
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v5, 0x0

    iput-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->preparingProfile:Z

    .line 386
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0, v4}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->finish(Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;)V

    return-void

    :catchall_3dd
    move-exception v0

    move-object v4, v0

    .line 380
    :goto_3df
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    sget-object v6, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    if-ne v0, v6, :cond_3ed

    .line 381
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    sget-object v6, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->DISCONNECTED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v6, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    :cond_3ed
    if-eqz v5, :cond_3f7

    .line 382
    :try_start_3ef
    invoke-virtual {v5}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->close()V
    :try_end_3f2
    .catch Ljava/io/IOException; {:try_start_3ef .. :try_end_3f2} :catch_3f3

    goto :goto_3f7

    :catch_3f3
    move-exception v0

    .line 383
    invoke-static {v3, v2, v0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    .line 384
    :cond_3f7
    :goto_3f7
    throw v4
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ResourceInstaller$SeedSource;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->createInstaller(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;ZLjava/io/File;)Lorg/efootballrevival/bootstrap/ResourceInstaller;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

.field final synthetic val$context:Landroid/content/Context;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Landroid/content/Context;)V
    .registers 3
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010,
            0x1010
        }
        names = {
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 439
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3;->val$context:Landroid/content/Context;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public open(Ljava/lang/String;)Ljava/io/InputStream;
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 441
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3;->val$context:Landroid/content/Context;

    invoke-virtual {v0}, Landroid/content/Context;->getAssets()Landroid/content/res/AssetManager;

    move-result-object v0

    new-instance v1, Ljava/lang/StringBuilder;

    const-string v2, "resource-bootstrap/seeds/"

    invoke-direct {v1, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {v1, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p1

    invoke-virtual {v0, p1}, Landroid/content/res/AssetManager;->open(Ljava/lang/String;)Ljava/io/InputStream;

    move-result-object p1

    return-object p1
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->bundledPackSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

.field final synthetic val$context:Landroid/content/Context;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Landroid/content/Context;)V
    .registers 3
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010,
            0x1010
        }
        names = {
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 455
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4;->val$context:Landroid/content/Context;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public open(Ljava/lang/String;)Ljava/io/InputStream;
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    const-string v0, "resource-bootstrap/packs/"

    .line 457
    :try_start_2
    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4;->val$context:Landroid/content/Context;

    invoke-virtual {v1}, Landroid/content/Context;->getAssets()Landroid/content/res/AssetManager;

    move-result-object v1

    new-instance v2, Ljava/lang/StringBuilder;

    invoke-direct {v2, v0}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {v2, p1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p1

    invoke-virtual {v1, p1}, Landroid/content/res/AssetManager;->open(Ljava/lang/String;)Ljava/io/InputStream;

    move-result-object p1
    :try_end_18
    .catch Ljava/io/FileNotFoundException; {:try_start_2 .. :try_end_18} :catch_19

    return-object p1

    :catch_19
    const/4 p1, 0x0

    return-object p1
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Ljava/lang/Runnable;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadUpdate()V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;)V
    .registers 2
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010
        }
        names = {
            null
        }
    .end annotation

    .line 493
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public run()V
    .registers 5

    .line 497
    :try_start_0
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v2, v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    iget-object v3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v3, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    invoke-static {v1, v2, v3}, Lorg/efootballrevival/bootstrap/ApkUpdater;->downloadAndVerify(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller;Lorg/efootballrevival/bootstrap/ApkUpdater$Info;)Ljava/io/File;

    move-result-object v1

    iput-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    .line 498
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->INSTALL_READY:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v1, "\u66f4\u65b0\u5df2\u4e0b\u8f7d"

    const-string v2, "\u70b9\u51fb\u5b89\u88c5\u66f4\u65b0\uff0c\u5728\u7cfb\u7edf\u9875\u9762\u786e\u8ba4\u8986\u76d6\u5b89\u88c5"

    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0
    :try_end_1c
    .catch Lorg/efootballrevival/bootstrap/ResourceInstaller$PausedException; {:try_start_0 .. :try_end_1c} :catch_25
    .catch Ljava/lang/Exception; {:try_start_0 .. :try_end_1c} :catch_1d

    goto :goto_2f

    :catch_1d
    move-exception v0

    .line 501
    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v1, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->failure(Ljava/lang/Exception;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    goto :goto_2f

    .line 500
    :catch_25
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const-string v1, "\u66f4\u65b0\u5df2\u6682\u505c"

    const-string v2, "\u5df2\u4fdd\u7559\u4e0b\u8f7d\u8fdb\u5ea6\uff0c\u53ef\u4ee5\u7ee7\u7eed\u4e0b\u8f7d\u6216\u5148\u8fdb\u5165\u6e38\u620f"

    invoke-virtual {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pausedState(Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    .line 502
    :goto_2f
    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v1, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->finish(Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;)V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Ljava/lang/Runnable;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->finish(Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

.field final synthetic val$result:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;)V
    .registers 3
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010,
            0x1010
        }
        names = {
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 508
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->val$result:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public run()V
    .registers 4

    .line 510
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v1, 0x0

    iput-boolean v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->val$result:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    iput-object v2, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 511
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    if-ne v0, v2, :cond_20

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->val$result:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    sget-object v2, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->ERROR:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    if-ne v0, v2, :cond_20

    .line 512
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v2, 0x1

    iput-boolean v2, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    .line 513
    :cond_20
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->enterAfterPause:Z

    if-eqz v0, :cond_36

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-eqz v0, :cond_36

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-boolean v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->enterAfterPause:Z

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->enterGame()V

    return-void

    .line 514
    :cond_36
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Ljava/lang/Runnable;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->progress(Ljava/lang/String;Ljava/lang/String;JJ)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;)V
    .registers 2
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010
        }
        names = {
            null
        }
    .end annotation

    .line 616
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public run()V
    .registers 5

    .line 618
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    monitor-enter v0

    :try_start_3
    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v2, 0x0

    # setter for: Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paintQueued:Z
    invoke-static {v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->access$802(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Z)Z

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-static {}, Landroid/os/SystemClock;->uptimeMillis()J

    move-result-wide v2

    # setter for: Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->lastPaint:J
    invoke-static {v1, v2, v3}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->access$902(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;J)J

    monitor-exit v0
    :try_end_13
    .catchall {:try_start_3 .. :try_end_13} :catchall_19

    .line 619
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    return-void

    :catchall_19
    move-exception v1

    .line 618
    :try_start_1a
    monitor-exit v0
    :try_end_1b
    .catchall {:try_start_1a .. :try_end_1b} :catchall_19

    throw v1
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Ljava/lang/Runnable;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

.field final synthetic val$current:Lorg/efootballrevival/bootstrap/BootstrapScreen;

.field final synthetic val$owner:Landroid/app/Activity;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Lorg/efootballrevival/bootstrap/BootstrapScreen;Landroid/app/Activity;)V
    .registers 4
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8010,
            0x1010,
            0x1010
        }
        names = {
            null,
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 652
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->val$current:Lorg/efootballrevival/bootstrap/BootstrapScreen;

    iput-object p3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->val$owner:Landroid/app/Activity;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public run()V
    .registers 5

    .line 654
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->screen:Ljava/lang/ref/WeakReference;

    invoke-virtual {v0}, Ljava/lang/ref/WeakReference;->get()Ljava/lang/Object;

    move-result-object v0

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->val$current:Lorg/efootballrevival/bootstrap/BootstrapScreen;

    const/4 v2, 0x0

    if-ne v0, v1, :cond_58

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->activity:Ljava/lang/ref/WeakReference;

    invoke-virtual {v0}, Ljava/lang/ref/WeakReference;->get()Ljava/lang/Object;

    move-result-object v0

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->val$owner:Landroid/app/Activity;

    if-ne v0, v1, :cond_58

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->val$current:Lorg/efootballrevival/bootstrap/BootstrapScreen;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/BootstrapScreen;->alive()Z

    move-result v0

    if-nez v0, :cond_22

    goto :goto_58

    .line 655
    :cond_22
    :try_start_22
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->requireReady()V
    :try_end_25
    .catch Ljava/io/IOException; {:try_start_22 .. :try_end_25} :catch_4c

    .line 657
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v1, 0x1

    iput-boolean v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->passNextLaunch:Z

    .line 658
    :try_start_2a
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->val$owner:Landroid/app/Activity;

    invoke-virtual {v0}, Landroid/app/Activity;->recreate()V
    :try_end_2f
    .catch Ljava/lang/RuntimeException; {:try_start_2a .. :try_end_2f} :catch_30

    return-void

    .line 660
    :catch_30
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-boolean v2, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->passNextLaunch:Z

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-boolean v2, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    .line 661
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    sget-object v1, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->ERROR:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v2, "\u8d44\u6e90\u5df2\u5c31\u7eea"

    const-string v3, "\u8bf7\u9000\u51fa\u540e\u91cd\u65b0\u6253\u5f00\u6e38\u620f"

    invoke-static {v1, v2, v3}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v1

    iput-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    return-void

    :catch_4c
    move-exception v0

    .line 656
    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v1, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceFailure(Ljava/io/IOException;)V

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    return-void

    .line 654
    :cond_58
    :goto_58
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;->this$0:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iput-boolean v2, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Coordinator.smali
--- BEGIN SMALI ---
.class final Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ResourceInstaller$Listener;
.implements Lorg/efootballrevival/bootstrap/BootstrapScreen$Listener;


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x1a
    name = "Coordinator"
.end annotation


# instance fields
.field activity:Ljava/lang/ref/WeakReference;
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "Ljava/lang/ref/WeakReference<",
            "Landroid/app/Activity;",
            ">;"
        }
    .end annotation
.end field

.field volatile allowTestRepository:Z

.field application:Landroid/content/Context;

.field awaitingProfile:Z

.field volatile buildRevision:J

.field volatile bundledResourcePacks:Z

.field volatile downloadedApk:Ljava/io/File;

.field enterAfterPause:Z

.field entering:Z

.field volatile installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

.field private lastPaint:J

.field final main:Landroid/os/Handler;

.field private measuredSpeed:D

.field volatile offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

.field volatile online:Z

.field private paintQueued:Z

.field passNextLaunch:Z

.field volatile pauseRequested:Z

.field volatile pausedFrom:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

.field volatile preparingProfile:Z

.field volatile releaseNotice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

.field volatile requireEncryptedResources:Z

.field volatile resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

.field volatile resourceVersion:Ljava/lang/String;

.field volatile resourcesReady:Z

.field volatile running:Z

.field screen:Ljava/lang/ref/WeakReference;
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "Ljava/lang/ref/WeakReference<",
            "Lorg/efootballrevival/bootstrap/BootstrapScreen;",
            ">;"
        }
    .end annotation
.end field

.field selectedProfile:Ljava/lang/String;

.field private speedBytes:J

.field private speedTask:Ljava/lang/String;

.field private speedTime:J

.field started:Z

.field volatile state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

.field volatile task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

.field volatile versionName:Ljava/lang/String;

.field final worker:Ljava/util/concurrent/ExecutorService;


# direct methods
.method private constructor <init>()V
    .registers 4

    .line 158
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    .line 159
    new-instance v0, Landroid/os/Handler;

    invoke-static {}, Landroid/os/Looper;->getMainLooper()Landroid/os/Looper;

    move-result-object v1

    invoke-direct {v0, v1}, Landroid/os/Handler;-><init>(Landroid/os/Looper;)V

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->main:Landroid/os/Handler;

    .line 160
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$1;

    invoke-direct {v0, p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$1;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;)V

    invoke-static {v0}, Ljava/util/concurrent/Executors;->newSingleThreadExecutor(Ljava/util/concurrent/ThreadFactory;)Ljava/util/concurrent/ExecutorService;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->worker:Ljava/util/concurrent/ExecutorService;

    .line 163
    new-instance v0, Ljava/lang/ref/WeakReference;

    const/4 v1, 0x0

    invoke-direct {v0, v1}, Ljava/lang/ref/WeakReference;-><init>(Ljava/lang/Object;)V

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->screen:Ljava/lang/ref/WeakReference;

    .line 164
    new-instance v0, Ljava/lang/ref/WeakReference;

    invoke-direct {v0, v1}, Ljava/lang/ref/WeakReference;-><init>(Ljava/lang/Object;)V

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->activity:Ljava/lang/ref/WeakReference;

    .line 165
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v1, "\u6b63\u5728\u8bfb\u53d6\u8d44\u6e90\u72b6\u6001"

    const-string v2, "\u8bf7\u7a0d\u5019\u2026"

    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 168
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->NOT_CHECKED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    const/4 v0, 0x1

    .line 173
    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    .line 174
    const-string v0, "original"

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    .line 177
    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    .line 178
    const-string v0, ""

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->versionName:Ljava/lang/String;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;

    const-wide/16 v1, 0x0

    .line 179
    iput-wide v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    .line 186
    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTask:Ljava/lang/String;

    return-void
.end method

.method synthetic constructor <init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$1;)V
    .registers 2

    .line 158
    invoke-direct {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;-><init>()V

    return-void
.end method

.method static synthetic access$802(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Z)Z
    .registers 2

    .line 158
    iput-boolean p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paintQueued:Z

    return p1
.end method

.method static synthetic access$902(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;J)J
    .registers 3

    .line 158
    iput-wide p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->lastPaint:J

    return-wide p1
.end method

.method private loadIdentity(Landroid/content/Context;)V
    .registers 7

    .line 212
    const-string v0, ""

    const-wide/16 v1, 0x0

    .line 215
    :try_start_4
    new-instance v3, Lorg/json/JSONObject;

    const-string v4, "resource-bootstrap/config.json"

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAsset(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;
    invoke-static {p1, v4}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$100(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;

    move-result-object v4

    invoke-direct {v3, v4}, Lorg/json/JSONObject;-><init>(Ljava/lang/String;)V

    .line 216
    const-string v4, "versionName"

    invoke-virtual {v3, v4, v0}, Lorg/json/JSONObject;->optString(Ljava/lang/String;Ljava/lang/String;)Ljava/lang/String;

    move-result-object v0

    .line 217
    const-string v4, "buildRevision"

    invoke-virtual {v3, v4, v1, v2}, Lorg/json/JSONObject;->optLong(Ljava/lang/String;J)J

    move-result-wide v1
    :try_end_1b
    .catch Ljava/lang/Exception; {:try_start_4 .. :try_end_1b} :catch_1b

    .line 219
    :catch_1b
    invoke-virtual {v0}, Ljava/lang/String;->isEmpty()Z

    move-result v3

    if-eqz v3, :cond_35

    .line 221
    :try_start_21
    invoke-virtual {p1}, Landroid/content/Context;->getPackageManager()Landroid/content/pm/PackageManager;

    move-result-object v3

    .line 222
    invoke-virtual {p1}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object p1

    const/4 v4, 0x0

    invoke-virtual {v3, p1, v4}, Landroid/content/pm/PackageManager;->getPackageInfo(Ljava/lang/String;I)Landroid/content/pm/PackageInfo;

    move-result-object p1

    .line 223
    iget-object v3, p1, Landroid/content/pm/PackageInfo;->versionName:Ljava/lang/String;

    if-eqz v3, :cond_35

    iget-object p1, p1, Landroid/content/pm/PackageInfo;->versionName:Ljava/lang/String;
    :try_end_34
    .catch Ljava/lang/Exception; {:try_start_21 .. :try_end_34} :catch_35

    move-object v0, p1

    .line 226
    :catch_35
    :cond_35
    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->versionName:Ljava/lang/String;

    .line 227
    iput-wide v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    return-void
.end method


# virtual methods
.method attach(Landroid/app/Activity;)V
    .registers 6

    .line 190
    invoke-virtual {p1}, Landroid/app/Activity;->getApplicationContext()Landroid/content/Context;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    .line 191
    iget-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->started:Z

    const/4 v2, 0x0

    if-eqz v1, :cond_f

    iget-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    if-eqz v1, :cond_2c

    :cond_f
    const/4 v1, 0x1

    .line 192
    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->started:Z

    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    .line 193
    invoke-static {v0}, Lorg/efootballrevival/bootstrap/PatchProfiles;->lastSelected(Landroid/content/Context;)Ljava/lang/String;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    .line 194
    iput-boolean v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    .line 195
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->NOT_CHECKED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    .line 196
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v1, "\u9009\u62e9\u672c\u6b21\u4f7f\u7528\u7684\u8865\u4e01"

    const-string v3, "\u5148\u9009\u62e9\u8865\u4e01\uff0c\u6216\u7ee7\u7eed\u4f7f\u7528\u4e0a\u6b21\u6210\u529f\u4f7f\u7528\u7684\u8865\u4e01\u3002\u5b58\u6863\u4e0e\u5171\u7528\u8d44\u6e90\u4f1a\u4fdd\u7559\u3002"

    invoke-static {v0, v1, v3}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 199
    :cond_2c
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    invoke-direct {p0, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->loadIdentity(Landroid/content/Context;)V

    .line 200
    new-instance v0, Ljava/lang/ref/WeakReference;

    invoke-direct {v0, p1}, Ljava/lang/ref/WeakReference;-><init>(Ljava/lang/Object;)V

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->activity:Ljava/lang/ref/WeakReference;

    .line 201
    new-instance v0, Ljava/lang/ref/WeakReference;

    new-instance v1, Lorg/efootballrevival/bootstrap/BootstrapScreen;

    invoke-direct {v1, p1, p0}, Lorg/efootballrevival/bootstrap/BootstrapScreen;-><init>(Landroid/app/Activity;Lorg/efootballrevival/bootstrap/BootstrapScreen$Listener;)V

    invoke-direct {v0, v1}, Ljava/lang/ref/WeakReference;-><init>(Ljava/lang/Object;)V

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->screen:Ljava/lang/ref/WeakReference;

    .line 202
    iput-boolean v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    .line 203
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    return-void
.end method

.method bundledPackSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;
    .registers 3

    .line 454
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->bundledResourcePacks:Z

    if-nez v0, :cond_6

    const/4 p1, 0x0

    return-object p1

    .line 455
    :cond_6
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4;

    invoke-direct {v0, p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$4;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Landroid/content/Context;)V

    return-object v0
.end method

.method createInstaller(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller;
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 431
    invoke-virtual {p1}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v0

    invoke-virtual {p0, p1, p2, p3, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->createInstaller(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;ZLjava/io/File;)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object p1

    return-object p1
.end method

.method createInstaller(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;ZLjava/io/File;)Lorg/efootballrevival/bootstrap/ResourceInstaller;
    .registers 13
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 434
    iget-object v0, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    invoke-virtual {v0, v1}, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->requireEncrypted(Z)V

    .line 435
    new-instance v2, Lorg/efootballrevival/bootstrap/ResourceInstaller;

    iget-object v0, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    invoke-static {p1, v0}, Lorg/efootballrevival/bootstrap/PatchProfiles;->sharedManifest(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object v4

    iget-object v5, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->baseUrl:Ljava/lang/String;

    iget-boolean v7, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->allowTestRepository:Z

    move-object v6, p0

    move-object v3, p4

    invoke-direct/range {v2 .. v7}, Lorg/efootballrevival/bootstrap/ResourceInstaller;-><init>(Ljava/io/File;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;Lorg/efootballrevival/bootstrap/ResourceInstaller$Listener;Z)V

    .line 436
    invoke-static {p1}, Lorg/efootballrevival/bootstrap/ProtectedGatewayAndroid;->resourceKeyProvider(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$KeyProvider;

    move-result-object p4

    invoke-virtual {v2, p4}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->setKeyProvider(Lorg/efootballrevival/bootstrap/ResourceInstaller$KeyProvider;)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object p4

    .line 437
    invoke-virtual {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->bundledPackSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;

    move-result-object v0

    invoke-virtual {p4, v0}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->setBundledPackSource(Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object p4

    .line 438
    invoke-virtual {p4, p3}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->setNetworkAllowed(Z)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object p3

    new-instance p4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3;

    invoke-direct {p4, p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$3;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Landroid/content/Context;)V

    .line 439
    invoke-virtual {p3, p4}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->setSeedSource(Lorg/efootballrevival/bootstrap/ResourceInstaller$SeedSource;)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object p3

    .line 444
    iget-object p2, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object p2, p2, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->packs:Ljava/util/List;

    invoke-interface {p2}, Ljava/util/List;->iterator()Ljava/util/Iterator;

    move-result-object p2

    :cond_3d
    invoke-interface {p2}, Ljava/util/Iterator;->hasNext()Z

    move-result p4

    if-eqz p4, :cond_54

    invoke-interface {p2}, Ljava/util/Iterator;->next()Ljava/lang/Object;

    move-result-object p4

    check-cast p4, Lorg/efootballrevival/bootstrap/ResourceInstaller$Pack;

    iget-boolean p4, p4, Lorg/efootballrevival/bootstrap/ResourceInstaller$Pack;->installedOnly:Z

    if-eqz p4, :cond_3d

    .line 447
    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadInstalledSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    invoke-static {p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$400(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p1

    invoke-virtual {p3, p1}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->reuseInstalled(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    :cond_54
    return-object p3
.end method

.method downloadUpdate()V
    .registers 4

    .line 489
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v0, :cond_4e

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    if-eqz v0, :cond_4e

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    if-eqz v0, :cond_4e

    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-nez v0, :cond_11

    goto :goto_4e

    .line 490
    :cond_11
    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    const/4 v0, 0x1

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    const/4 v0, 0x0

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    const/4 v0, 0x0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    .line 491
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->hasInternet(Landroid/content/Context;)Z
    invoke-static {v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$300(Landroid/content/Context;)Z

    move-result v0

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->resume()V

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    iget-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    invoke-virtual {v0, v1}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->setNetworkAllowed(Z)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resetSpeed()V

    .line 492
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v1, "\u6b63\u5728\u51c6\u5907\u5e94\u7528\u66f4\u65b0"

    const-string v2, "\u66f4\u65b0\u4f1a\u8986\u76d6\u5f53\u524d\u5e94\u7528\u5e76\u4fdd\u7559\u6570\u636e"

    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    .line 493
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->worker:Ljava/util/concurrent/ExecutorService;

    new-instance v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;

    invoke-direct {v1, p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$5;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;)V

    invoke-interface {v0, v1}, Ljava/util/concurrent/ExecutorService;->execute(Ljava/lang/Runnable;)V

    :cond_4e
    :goto_4e
    return-void
.end method

.method enterGame()V
    .registers 16

    .line 565
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-eqz v0, :cond_26

    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v0, :cond_9

    goto :goto_26

    .line 566
    :cond_9
    new-instance v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    sget-object v2, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->READY:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    sget-object v10, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->NONE:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    const-string v13, ""

    const/4 v14, 0x1

    const-string v3, "\u8d44\u6e90\u5df2\u5c31\u7eea"

    const-string v4, "\u6b63\u5728\u8fdb\u5165\u6e38\u620f\u2026"

    const-string v5, ""

    const-wide/16 v6, 0x1

    const-wide/16 v8, 0x1

    const-wide/16 v11, 0x0

    invoke-direct/range {v1 .. v14}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V

    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 567
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    :cond_26
    :goto_26
    return-void
.end method

.method failure(Ljava/lang/Exception;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;
    .registers 20

    move-object/from16 v0, p0

    move-object/from16 v1, p1

    .line 520
    invoke-virtual {v1}, Ljava/lang/Exception;->getMessage()Ljava/lang/String;

    move-result-object v2

    if-nez v2, :cond_12

    .line 521
    invoke-virtual {v1}, Ljava/lang/Object;->getClass()Ljava/lang/Class;

    move-result-object v2

    invoke-virtual {v2}, Ljava/lang/Class;->getSimpleName()Ljava/lang/String;

    move-result-object v2

    .line 523
    :cond_12
    instance-of v3, v1, Lorg/efootballrevival/bootstrap/ResourceInstaller$OfflineRequiredException;

    if-eqz v3, :cond_1a

    .line 524
    const-string v3, "\u5f53\u524d\u6ca1\u6709\u7f51\u7edc\uff0c\u4ecd\u6709\u5fc5\u9700\u8d44\u6e90\u672a\u51c6\u5907\u597d\u3002\u8fde\u63a5\u7f51\u7edc\u540e\u53ef\u7ee7\u7eed\uff0c\u5df2\u5b8c\u6210\u5185\u5bb9\u4f1a\u4fdd\u7559\u3002"

    :goto_18
    move-object v7, v3

    goto :goto_53

    .line 525
    :cond_1a
    instance-of v3, v1, Ljava/net/UnknownHostException;

    if-nez v3, :cond_50

    instance-of v3, v1, Ljava/net/SocketTimeoutException;

    if-nez v3, :cond_50

    const-string v3, "HTTP"

    invoke-virtual {v2, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v3, :cond_50

    const-string v3, "resolve host"

    .line 526
    invoke-virtual {v2, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v3, :cond_50

    const-string v3, "\u8fde\u63a5"

    invoke-virtual {v2, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v3, :cond_50

    const-string v3, "\u4e0b\u8f7d"

    invoke-virtual {v2, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-eqz v3, :cond_43

    goto :goto_50

    .line 528
    :cond_43
    const-string v3, "\u7a7a\u95f4"

    invoke-virtual {v2, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-eqz v3, :cond_4d

    move-object v7, v2

    goto :goto_53

    .line 529
    :cond_4d
    const-string v3, "\u8d44\u6e90\u51c6\u5907\u6682\u672a\u5b8c\u6210\uff0c\u5df2\u4fdd\u7559\u73b0\u6709\u6587\u4ef6\u3002\u53ef\u91cd\u8bd5\u6216\u67e5\u770b\u8be6\u7ec6\u539f\u56e0\u3002"

    goto :goto_18

    .line 527
    :cond_50
    :goto_50
    const-string v3, "\u6682\u65f6\u65e0\u6cd5\u5b8c\u6210\u4e0b\u8f7d\uff0c\u8bf7\u68c0\u67e5\u7f51\u7edc\u540e\u91cd\u8bd5\u3002\u5df2\u4e0b\u8f7d\u5185\u5bb9\u4f1a\u4fdd\u7559\u3002"

    goto :goto_18

    .line 530
    :goto_53
    new-instance v3, Ljava/lang/StringBuilder;

    invoke-virtual {v1}, Ljava/lang/Object;->getClass()Ljava/lang/Class;

    move-result-object v1

    invoke-virtual {v1}, Ljava/lang/Class;->getSimpleName()Ljava/lang/String;

    move-result-object v1

    invoke-direct {v3, v1}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    const-string v1, ": "

    invoke-virtual {v3, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v3, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    .line 531
    iget-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    if-eqz v1, :cond_92

    .line 533
    invoke-virtual {v1}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->diagnostics()Ljava/util/List;

    move-result-object v1

    .line 534
    invoke-interface {v1}, Ljava/util/List;->iterator()Ljava/util/Iterator;

    move-result-object v1

    :goto_74
    invoke-interface {v1}, Ljava/util/Iterator;->hasNext()Z

    move-result v2

    if-eqz v2, :cond_92

    invoke-interface {v1}, Ljava/util/Iterator;->next()Ljava/lang/Object;

    move-result-object v2

    check-cast v2, Ljava/lang/String;

    invoke-virtual {v3}, Ljava/lang/StringBuilder;->length()I

    move-result v4

    const/16 v5, 0x2ee0

    if-le v4, v5, :cond_89

    goto :goto_92

    :cond_89
    const/16 v4, 0xa

    invoke-virtual {v3, v4}, Ljava/lang/StringBuilder;->append(C)Ljava/lang/StringBuilder;

    invoke-virtual {v3, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    goto :goto_74

    .line 536
    :cond_92
    :goto_92
    new-instance v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    sget-object v5, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->ERROR:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    iget-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    if-ne v1, v2, :cond_9f

    const-string v1, "\u5e94\u7528\u66f4\u65b0\u672a\u5b8c\u6210"

    goto :goto_a1

    :cond_9f
    const-string v1, "\u8d44\u6e90\u51c6\u5907\u672a\u5b8c\u6210"

    :goto_a1
    move-object v6, v1

    sget-object v13, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->NONE:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    .line 537
    invoke-virtual {v3}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v16

    const/16 v17, 0x0

    const-string v8, ""

    const-wide/16 v9, 0x0

    const-wide/16 v11, 0x0

    const-wide/16 v14, 0x0

    invoke-direct/range {v4 .. v17}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V

    return-object v4
.end method

.method fallBackToInstalled(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Ljava/lang/Exception;)Z
    .registers 14

    const/4 v9, 0x0

    if-nez p2, :cond_4

    return v9

    .line 405
    :cond_4
    :try_start_4
    const-string v2, "\u68c0\u67e5\u8d44\u6e90"

    const-string v3, "\u66f4\u65b0\u672a\u5b8c\u6210\uff0c\u7ee7\u7eed\u4f7f\u7528\u4e0a\u6b21\u5df2\u9a8c\u8bc1\u7684\u8d44\u6e90"

    const-wide/16 v4, 0x0

    const-wide/16 v6, 0x0

    move-object v1, p0

    invoke-virtual/range {v1 .. v7}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->progress(Ljava/lang/String;Ljava/lang/String;JJ)V

    .line 406
    iget-object v0, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->resourceVersion:Ljava/lang/String;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;

    .line 407
    invoke-virtual {p1}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v0

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    .line 408
    invoke-static {p1}, Lorg/efootballrevival/bootstrap/ProtectedGatewayAndroid;->resourceKeyProvider(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$KeyProvider;

    move-result-object v5

    iget-boolean v6, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->requireEncryptedResources:Z

    .line 409
    invoke-virtual/range {p0 .. p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->bundledPackSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;

    move-result-object v7

    iget-object v8, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    const/4 v3, 0x0

    move-object v4, p0

    move-object v1, v0

    move-object v0, p1

    .line 407
    invoke-static/range {v0 .. v8}, Lorg/efootballrevival/bootstrap/PatchProfiles;->installAt(Landroid/content/Context;Ljava/io/File;Ljava/lang/String;ZLorg/efootballrevival/bootstrap/ResourceInstaller$Listener;Lorg/efootballrevival/bootstrap/ResourceInstaller$KeyProvider;ZLorg/efootballrevival/bootstrap/ResourceInstaller$BundledPackSource;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;)V

    .line 410
    iget-object v2, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    .line 411
    invoke-static {p1, v2, v3}, Lorg/efootballrevival/bootstrap/PatchProfiles;->activeManifest(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object v2

    iget-object v2, v2, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->entries:Ljava/util/List;

    .line 412
    invoke-virtual {p1}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v3

    iget-object v4, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-wide v4, v4, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->versionCode:J

    invoke-static {v3, v4, v5, v2}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->activate(Ljava/io/File;JLjava/util/Collection;)V

    .line 413
    iget-object v2, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    # invokes: Lorg/efootballrevival/bootstrap/ResourceBootstrap;->activateHotUpdate(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V
    invoke-static {p1, v2, v3}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->access$700(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V

    const/4 v0, 0x1

    .line 414
    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z
    :try_end_4e
    .catch Ljava/lang/Exception; {:try_start_4 .. :try_end_4e} :catch_4f

    return v0

    :catch_4f
    move-exception v0

    .line 417
    invoke-virtual {p3, v0}, Ljava/lang/Exception;->addSuppressed(Ljava/lang/Throwable;)V

    .line 418
    iput-boolean v9, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    return v9
.end method

.method finish(Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;)V
    .registers 4

    .line 508
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->main:Landroid/os/Handler;

    new-instance v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;

    invoke-direct {v1, p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$6;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;)V

    invoke-virtual {v0, v1}, Landroid/os/Handler;->post(Ljava/lang/Runnable;)Z

    return-void
.end method

.method newerApk(Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;)Lorg/efootballrevival/bootstrap/ApkUpdater$Info;
    .registers 8

    .line 472
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    const/4 v1, 0x0

    if-eqz v0, :cond_1a

    iget-object v0, p1, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->apk:Lorg/json/JSONObject;

    if-nez v0, :cond_a

    goto :goto_1a

    .line 474
    :cond_a
    :try_start_a
    new-instance v0, Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    iget-object p1, p1, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->apk:Lorg/json/JSONObject;

    invoke-direct {v0, p1}, Lorg/efootballrevival/bootstrap/ApkUpdater$Info;-><init>(Lorg/json/JSONObject;)V

    .line 475
    iget-wide v2, v0, Lorg/efootballrevival/bootstrap/ApkUpdater$Info;->buildRevision:J

    iget-wide v4, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J
    :try_end_15
    .catch Ljava/io/IOException; {:try_start_a .. :try_end_15} :catch_1a

    cmp-long p1, v2, v4

    if-lez p1, :cond_1a

    return-object v0

    :catch_1a
    :cond_1a
    :goto_1a
    return-object v1
.end method

.method public onDownloadUpdate()V
    .registers 1

    .line 547
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadUpdate()V

    return-void
.end method

.method public onEnterGame()V
    .registers 2

    .line 560
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-nez v0, :cond_5

    return-void

    .line 561
    :cond_5
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v0, :cond_10

    const/4 v0, 0x1

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->enterAfterPause:Z

    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->onPause()V

    return-void

    .line 562
    :cond_10
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->enterGame()V

    return-void
.end method

.method public onInstallUpdate()V
    .registers 4

    .line 549
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->activity:Ljava/lang/ref/WeakReference;

    invoke-virtual {v0}, Ljava/lang/ref/WeakReference;->get()Ljava/lang/Object;

    move-result-object v0

    check-cast v0, Landroid/app/Activity;

    .line 550
    iget-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v1, :cond_3b

    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    if-eqz v1, :cond_3b

    if-eqz v0, :cond_3b

    invoke-virtual {v0}, Landroid/app/Activity;->isFinishing()Z

    move-result v1

    if-eqz v1, :cond_19

    goto :goto_3b

    .line 552
    :cond_19
    :try_start_19
    iget-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    invoke-static {v0, v1}, Lorg/efootballrevival/bootstrap/ApkUpdater;->requestInstall(Landroid/app/Activity;Ljava/io/File;)Z

    move-result v0

    .line 553
    sget-object v1, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->INSTALL_READY:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v2, "\u5b89\u88c5\u5e94\u7528\u66f4\u65b0"

    if-eqz v0, :cond_28

    .line 554
    const-string v0, "\u8bf7\u5728\u7cfb\u7edf\u9875\u9762\u786e\u8ba4\u5b89\u88c5\uff0c\u53d6\u6d88\u540e\u4ecd\u53ef\u8fdb\u5165\u6e38\u620f"

    goto :goto_2a

    .line 555
    :cond_28
    const-string v0, "\u8bf7\u5141\u8bb8\u6b64\u5e94\u7528\u5b89\u88c5\u66f4\u65b0\uff0c\u8fd4\u56de\u540e\u518d\u6b21\u70b9\u51fb\u5b89\u88c5\u66f4\u65b0"

    .line 553
    :goto_2a
    invoke-static {v1, v2, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;
    :try_end_30
    .catch Ljava/lang/Exception; {:try_start_19 .. :try_end_30} :catch_31

    goto :goto_38

    :catch_31
    move-exception v0

    .line 556
    invoke-virtual {p0, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->failure(Ljava/lang/Exception;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 557
    :goto_38
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    :cond_3b
    :goto_3b
    return-void
.end method

.method public onPause()V
    .registers 4

    .line 541
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v0, :cond_28

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    if-eqz v0, :cond_28

    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->preparingProfile:Z

    if-eqz v0, :cond_d

    goto :goto_28

    .line 542
    :cond_d
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pausedFrom:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    const/4 v0, 0x1

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    invoke-virtual {v0}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->requestPause()V

    .line 543
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v1, "\u6b63\u5728\u6682\u505c"

    const-string v2, "\u6b63\u5728\u4fdd\u5b58\u5df2\u5b8c\u6210\u7684\u8fdb\u5ea6\u2026"

    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    :cond_28
    :goto_28
    return-void
.end method

.method public onResume()V
    .registers 3

    .line 545
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    if-ne v0, v1, :cond_a

    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadUpdate()V

    return-void

    :cond_a
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    invoke-virtual {p0, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->startResources(Landroid/content/Context;)V

    return-void
.end method

.method public onRetry()V
    .registers 1

    .line 546
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->onResume()V

    return-void
.end method

.method public onSelectProfile(Ljava/lang/String;)V
    .registers 3

    .line 231
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v0, :cond_1b

    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    if-eqz v0, :cond_1b

    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    invoke-static {v0, p1}, Lorg/efootballrevival/bootstrap/PatchProfiles;->available(Landroid/content/Context;Ljava/lang/String;)Z

    move-result v0

    if-nez v0, :cond_11

    goto :goto_1b

    .line 232
    :cond_11
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->selectedProfile:Ljava/lang/String;

    const/4 p1, 0x0

    iput-boolean p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    .line 233
    iget-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    invoke-virtual {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->startResources(Landroid/content/Context;)V

    :cond_1b
    :goto_1b
    return-void
.end method

.method paint()V
    .registers 21

    move-object/from16 v0, p0

    .line 627
    iget-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->screen:Ljava/lang/ref/WeakReference;

    invoke-virtual {v1}, Ljava/lang/ref/WeakReference;->get()Ljava/lang/Object;

    move-result-object v1

    check-cast v1, Lorg/efootballrevival/bootstrap/BootstrapScreen;

    iget-object v2, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->activity:Ljava/lang/ref/WeakReference;

    invoke-virtual {v2}, Ljava/lang/ref/WeakReference;->get()Ljava/lang/Object;

    move-result-object v2

    check-cast v2, Landroid/app/Activity;

    if-eqz v1, :cond_177

    .line 628
    invoke-virtual {v1}, Lorg/efootballrevival/bootstrap/BootstrapScreen;->alive()Z

    move-result v3

    if-eqz v3, :cond_177

    if-nez v2, :cond_1e

    goto/16 :goto_177

    .line 629
    :cond_1e
    iget-object v3, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 630
    iget-object v4, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    sget-object v5, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->PAUSED:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    if-ne v4, v5, :cond_28

    const/4 v4, 0x1

    goto :goto_29

    :cond_28
    const/4 v4, 0x0

    .line 631
    :goto_29
    iget-object v5, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    sget-object v8, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->ERROR:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    if-ne v5, v8, :cond_31

    const/4 v5, 0x1

    goto :goto_32

    :cond_31
    const/4 v5, 0x0

    .line 632
    :goto_32
    iget-boolean v8, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-eqz v8, :cond_3c

    iget-boolean v8, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v8, :cond_3c

    const/4 v8, 0x1

    goto :goto_3d

    :cond_3c
    const/4 v8, 0x0

    .line 633
    :goto_3d
    iget-boolean v9, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v9, :cond_4f

    iget-object v9, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    if-eqz v9, :cond_4f

    iget-boolean v9, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    if-nez v9, :cond_4f

    iget-boolean v9, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->preparingProfile:Z

    if-nez v9, :cond_4f

    const/4 v9, 0x1

    goto :goto_50

    :cond_4f
    const/4 v9, 0x0

    .line 634
    :goto_50
    new-instance v10, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    iget-object v11, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    invoke-direct {v10, v11}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;)V

    iget-object v11, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->versionName:Ljava/lang/String;

    iget-wide v12, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    .line 635
    invoke-virtual {v10, v11, v12, v13}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->version(Ljava/lang/String;J)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v10

    iget-object v11, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;

    invoke-virtual {v10, v11}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->resourceVersion(Ljava/lang/String;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v10

    iget-object v11, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    invoke-virtual {v10, v11}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->resourceConnection(Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v10

    iget-boolean v11, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    .line 636
    invoke-virtual {v10, v11}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->resourcesReady(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v10

    iget-object v11, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->title:Ljava/lang/String;

    iget-object v12, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->message:Ljava/lang/String;

    invoke-virtual {v10, v11, v12}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->text(Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v13

    iget-object v14, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->task:Ljava/lang/String;

    iget-wide v10, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->done:J

    iget-wide v6, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->total:J

    iget-object v15, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->unit:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    move-wide/from16 v17, v6

    move-object/from16 v19, v15

    move-wide v15, v10

    .line 637
    invoke-virtual/range {v13 .. v19}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->progress(Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v6

    iget-wide v10, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->speed:D

    invoke-virtual {v6, v10, v11}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->speed(D)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v6

    new-instance v7, Ljava/lang/StringBuilder;

    const-string v10, "\u5e94\u7528 "

    invoke-direct {v7, v10}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    iget-object v10, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->versionName:Ljava/lang/String;

    invoke-virtual {v7, v10}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v10, " \u00b7 \u6784\u5efa "

    invoke-virtual {v7, v10}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v10, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->buildRevision:J

    invoke-virtual {v7, v10, v11}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v10, "\n\u8d44\u6e90 "

    invoke-virtual {v7, v10}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-object v10, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceVersion:Ljava/lang/String;

    invoke-virtual {v7, v10}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v7}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v7

    .line 638
    invoke-virtual {v6, v7}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->details(Ljava/lang/String;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v6

    iget-object v7, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->error:Ljava/lang/String;

    .line 639
    invoke-virtual {v6, v7}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->errorDetails(Ljava/lang/String;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v6

    invoke-virtual {v6, v9}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->canPause(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v6

    if-eqz v4, :cond_ca

    iget-boolean v4, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v4, :cond_ca

    const/4 v4, 0x1

    goto :goto_cb

    :cond_ca
    const/4 v4, 0x0

    :goto_cb
    invoke-virtual {v6, v4}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->canResume(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v4

    if-eqz v5, :cond_db

    iget-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v5, :cond_db

    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    if-nez v5, :cond_db

    const/4 v5, 0x1

    goto :goto_dc

    :cond_db
    const/4 v5, 0x0

    .line 640
    :goto_dc
    invoke-virtual {v4, v5}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->canRetry(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v4

    if-eqz v8, :cond_f6

    iget-object v5, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    sget-object v6, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->UPDATE_AVAILABLE:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    if-ne v5, v6, :cond_f6

    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->releaseNotice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    if-nez v5, :cond_f6

    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    if-eqz v5, :cond_f6

    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    if-nez v5, :cond_f6

    const/4 v5, 0x1

    goto :goto_f7

    :cond_f6
    const/4 v5, 0x0

    .line 641
    :goto_f7
    invoke-virtual {v4, v5}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->canDownloadUpdate(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v4

    if-eqz v8, :cond_103

    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    if-eqz v5, :cond_103

    const/4 v5, 0x1

    goto :goto_104

    :cond_103
    const/4 v5, 0x0

    .line 643
    :goto_104
    invoke-virtual {v4, v5}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->canInstallUpdate(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v4

    iget-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-eqz v5, :cond_118

    iget-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v5, :cond_116

    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v6, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    if-ne v5, v6, :cond_118

    :cond_116
    const/4 v5, 0x1

    goto :goto_119

    :cond_118
    const/4 v5, 0x0

    .line 644
    :goto_119
    invoke-virtual {v4, v5}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->canEnterGame(Z)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v4

    .line 645
    iget-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v5, :cond_124

    const-string v5, "\u6682\u505c\u66f4\u65b0\u5e76\u8fdb\u5165\u6e38\u620f"

    goto :goto_126

    :cond_124
    const-string v5, "\u8fdb\u5165\u6e38\u620f"

    :goto_126
    invoke-virtual {v4, v5}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->enterGameLabel(Ljava/lang/String;)Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;

    move-result-object v4

    invoke-virtual {v4}, Lorg/efootballrevival/bootstrap/BootstrapScreen$Model$Builder;->build()Lorg/efootballrevival/bootstrap/BootstrapScreen$Model;

    move-result-object v4

    .line 646
    iget-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    if-eqz v5, :cond_138

    iget-boolean v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v5, :cond_138

    const/4 v6, 0x1

    goto :goto_139

    :cond_138
    const/4 v6, 0x0

    :goto_139
    iget-object v5, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    invoke-static {v5}, Lorg/efootballrevival/bootstrap/PatchProfiles;->lastSelected(Landroid/content/Context;)Ljava/lang/String;

    move-result-object v5

    invoke-virtual {v1, v6, v5}, Lorg/efootballrevival/bootstrap/BootstrapScreen;->profileChoice(ZLjava/lang/String;)V

    .line 647
    invoke-virtual {v1, v4}, Lorg/efootballrevival/bootstrap/BootstrapScreen;->render(Lorg/efootballrevival/bootstrap/BootstrapScreen$Model;)V

    .line 648
    iget-boolean v4, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    const/16 v5, 0x80

    if-eqz v4, :cond_153

    invoke-virtual {v2}, Landroid/app/Activity;->getWindow()Landroid/view/Window;

    move-result-object v4

    invoke-virtual {v4, v5}, Landroid/view/Window;->addFlags(I)V

    goto :goto_15a

    .line 649
    :cond_153
    invoke-virtual {v2}, Landroid/app/Activity;->getWindow()Landroid/view/Window;

    move-result-object v4

    invoke-virtual {v4, v5}, Landroid/view/Window;->clearFlags(I)V

    .line 650
    :goto_15a
    iget-boolean v3, v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->complete:Z

    if-eqz v3, :cond_177

    iget-boolean v3, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    if-eqz v3, :cond_177

    iget-boolean v3, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-nez v3, :cond_177

    iget-boolean v3, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    if-nez v3, :cond_177

    const/4 v3, 0x1

    .line 651
    iput-boolean v3, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    .line 652
    iget-object v3, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->main:Landroid/os/Handler;

    new-instance v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;

    invoke-direct {v4, v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$8;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Lorg/efootballrevival/bootstrap/BootstrapScreen;Landroid/app/Activity;)V

    invoke-virtual {v3, v4}, Landroid/os/Handler;->post(Ljava/lang/Runnable;)Z

    :cond_177
    :goto_177
    return-void
.end method

.method pausedState(Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;
    .registers 19

    move-object/from16 v0, p0

    .line 424
    iget-object v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pausedFrom:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 425
    new-instance v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    sget-object v3, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->PAUSED:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    if-nez v1, :cond_d

    const-string v4, ""

    goto :goto_f

    :cond_d
    iget-object v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->task:Ljava/lang/String;

    :goto_f
    move-object v6, v4

    const-wide/16 v4, 0x0

    if-nez v1, :cond_16

    move-wide v7, v4

    goto :goto_18

    .line 426
    :cond_16
    iget-wide v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->done:J

    :goto_18
    if-nez v1, :cond_1b

    goto :goto_1d

    :cond_1b
    iget-wide v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->total:J

    :goto_1d
    move-wide v9, v4

    if-nez v1, :cond_23

    .line 427
    sget-object v1, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->NONE:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    goto :goto_25

    :cond_23
    iget-object v1, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->unit:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    :goto_25
    move-object v11, v1

    const-string v14, ""

    const/4 v15, 0x0

    const-wide/16 v12, 0x0

    move-object/from16 v4, p1

    move-object/from16 v5, p2

    invoke-direct/range {v2 .. v15}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V

    return-object v2
.end method

.method previousResourcesUsable(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;)Z
    .registers 6

    const/4 v0, 0x0

    if-eqz p2, :cond_1d

    if-eqz p3, :cond_1d

    .line 392
    iget-object v1, p2, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object v1, v1, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->identity:Ljava/lang/String;

    iget-object p3, p3, Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;->manifest:Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    iget-object p3, p3, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->identity:Ljava/lang/String;

    invoke-virtual {v1, p3}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result p3

    if-eqz p3, :cond_14

    goto :goto_1d

    .line 393
    :cond_14
    :try_start_14
    invoke-virtual {p0, p1, p2, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->createInstaller(Landroid/content/Context;Lorg/efootballrevival/bootstrap/UpdateChannel$Selection;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller;

    move-result-object p1

    invoke-virtual {p1}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->isReady()Z

    move-result p1
    :try_end_1c
    .catch Ljava/io/IOException; {:try_start_14 .. :try_end_1c} :catch_1d

    return p1

    :catch_1d
    :cond_1d
    :goto_1d
    return v0
.end method

.method public progress(Ljava/lang/String;Ljava/lang/String;JJ)V
    .registers 27

    move-object/from16 v1, p0

    move-object/from16 v0, p1

    move-object/from16 v6, p2

    move-wide/from16 v7, p3

    .line 572
    sget-object v2, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->NONE:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    .line 574
    const-string v3, "\u8865\u4e01"

    invoke-virtual {v0, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    const-wide/16 v9, 0x0

    if-eqz v3, :cond_24

    .line 575
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->DEPLOYING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v2, "\u6b63\u5728\u5207\u6362\u8865\u4e01"

    .line 576
    const-string v3, "\u5148\u6821\u9a8c\u65b0\u8865\u4e01\uff0c\u518d\u66ff\u6362\u65e7\u8865\u4e01\u4e13\u5c5e\u6587\u4ef6\u3002\u5b58\u6863\u4e0d\u4f1a\u5220\u9664\u3002"

    .line 577
    sget-object v11, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->FILES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    :goto_1c
    move-object v4, v2

    move-object v5, v3

    move-wide v12, v9

    const-wide/16 v16, 0x0

    :goto_21
    move-object v3, v0

    goto/16 :goto_137

    .line 578
    :cond_24
    const-string v3, "\u81ea\u52a8\u91cd\u8bd5"

    invoke-virtual {v3, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    if-eqz v3, :cond_3f

    .line 579
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->RETRYING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v2, "\u8fde\u63a5\u4e2d\u65ad\uff0c\u6b63\u5728\u81ea\u52a8\u91cd\u8bd5"

    .line 580
    iget-boolean v3, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->preparingProfile:Z

    if-eqz v3, :cond_37

    .line 581
    const-string v3, "\u8865\u4e01\u8fde\u63a5\u6682\u65f6\u4e2d\u65ad\uff0c\u6700\u591a\u81ea\u52a8\u91cd\u8bd5\u4e24\u6b21\u3002\u5df2\u5b8c\u6210\u5185\u5bb9\u4f1a\u4fdd\u7559\uff1b\u4ecd\u5931\u8d25\u53ef\u91cd\u8bd5\u6216\u9009\u62e9\u5176\u4ed6\u8865\u4e01\u3002"

    goto :goto_39

    .line 582
    :cond_37
    const-string v3, "\u5df2\u4e0b\u8f7d\u7684\u5185\u5bb9\u4f1a\u4fdd\u7559\u3002\u7f51\u7edc\u6062\u590d\u540e\u4f1a\u81ea\u52a8\u7ee7\u7eed\uff0c\u4e5f\u53ef\u4ee5\u5148\u6682\u505c\u4e0b\u8f7d\u3002"

    .line 583
    :goto_39
    sget-object v11, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->BYTES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    invoke-virtual {v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resetSpeed()V

    goto :goto_1c

    .line 584
    :cond_3f
    const-string v3, "\u4e0b\u8f7d"

    invoke-virtual {v3, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    if-eqz v3, :cond_a4

    .line 585
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->DOWNLOADING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    iget-object v2, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    if-ne v2, v3, :cond_52

    const-string v2, "\u6b63\u5728\u4e0b\u8f7d\u5e94\u7528\u66f4\u65b0"

    goto :goto_54

    :cond_52
    const-string v2, "\u6b63\u5728\u4e0b\u8f7d\u8d44\u6e90"

    .line 586
    :goto_54
    const-string v3, "\u5df2\u5b8c\u6210\u7684\u5185\u5bb9\u4f1a\u4fdd\u7559\uff0c\u4e2d\u65ad\u540e\u53ef\u4ee5\u7ee7\u7eed\u4e0b\u8f7d"

    sget-object v11, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->BYTES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    .line 587
    invoke-static {}, Landroid/os/SystemClock;->elapsedRealtime()J

    move-result-wide v12

    .line 588
    monitor-enter p0

    .line 589
    :try_start_5d
    iget-object v14, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTask:Ljava/lang/String;

    invoke-virtual {v6, v14}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v14

    if-eqz v14, :cond_90

    iget-wide v14, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedBytes:J

    cmp-long v16, v7, v14

    if-ltz v16, :cond_90

    const-wide/16 v16, 0x0

    iget-wide v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTime:J

    cmp-long v18, v4, v16

    if-nez v18, :cond_74

    goto :goto_92

    :cond_74
    sub-long v9, v12, v4

    const-wide/16 v18, 0x258

    cmp-long v9, v9, v18

    if-ltz v9, :cond_9a

    sub-long v9, v7, v14

    long-to-double v9, v9

    const-wide v14, 0x408f400000000000L    # 1000.0

    mul-double/2addr v9, v14

    sub-long v4, v12, v4

    long-to-double v4, v4

    div-double/2addr v9, v4

    .line 592
    iput-wide v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->measuredSpeed:D

    .line 593
    iput-wide v12, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTime:J

    iput-wide v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedBytes:J

    goto :goto_9a

    :cond_90
    const-wide/16 v16, 0x0

    .line 590
    :goto_92
    iput-object v6, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTask:Ljava/lang/String;

    iput-wide v12, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTime:J

    iput-wide v7, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedBytes:J

    iput-wide v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->measuredSpeed:D

    .line 595
    :cond_9a
    :goto_9a
    iget-wide v9, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->measuredSpeed:D

    .line 596
    monitor-exit p0

    move-object v4, v2

    move-object v5, v3

    move-wide v12, v9

    goto :goto_21

    :catchall_a1
    move-exception v0

    monitor-exit p0
    :try_end_a3
    .catchall {:try_start_5d .. :try_end_a3} :catchall_a1

    throw v0

    :cond_a4
    const-wide/16 v16, 0x0

    .line 597
    const-string v3, "\u6821\u9a8c"

    invoke-virtual {v3, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    if-eqz v3, :cond_c0

    .line 598
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->VERIFYING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    iget-object v2, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v3, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    if-ne v2, v3, :cond_b9

    const-string v2, "\u6b63\u5728\u6821\u9a8c\u5e94\u7528\u66f4\u65b0"

    goto :goto_bb

    :cond_b9
    const-string v2, "\u6b63\u5728\u6821\u9a8c\u672c\u5730\u8d44\u6e90"

    .line 599
    :goto_bb
    const-string v3, "\u6b63\u5728\u8bfb\u53d6\u672c\u5730\u6587\u4ef6\uff0c\u4e0d\u6d88\u8017\u6d41\u91cf"

    sget-object v4, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->BYTES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    goto :goto_d0

    .line 600
    :cond_c0
    const-string v3, "\u89e3\u5bc6"

    invoke-virtual {v3, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    if-eqz v3, :cond_d7

    .line 601
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->VERIFYING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v2, "\u6b63\u5728\u89e3\u5bc6\u5e76\u6821\u9a8c\u8d44\u6e90"

    .line 602
    const-string v3, "\u6b63\u5728\u8bfb\u53d6\u672c\u5730\u6587\u4ef6\uff0c\u4e0d\u6d88\u8017\u6d41\u91cf"

    sget-object v4, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->BYTES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    :goto_d0
    move-object v5, v3

    move-object v11, v4

    move-wide v12, v9

    move-object v3, v0

    move-object v4, v2

    goto/16 :goto_137

    .line 603
    :cond_d7
    const-string v3, "\u51c6\u5907"

    invoke-virtual {v0, v3}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    if-nez v3, :cond_12e

    const-string v3, "\u89e3\u538b"

    invoke-virtual {v0, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v3, :cond_12e

    const-string v3, "\u90e8\u7f72"

    invoke-virtual {v0, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v3, :cond_12e

    const-string v3, "\u5b89\u88c5"

    invoke-virtual {v0, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v3, :cond_12e

    const-string v3, "\u5bfc\u5165"

    invoke-virtual {v0, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-eqz v3, :cond_100

    goto :goto_12e

    .line 607
    :cond_100
    sget-object v3, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v4, "\u5b8c\u6210"

    invoke-virtual {v4, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v4

    if-eqz v4, :cond_10d

    const-string v0, "\u8d44\u6e90\u68c0\u67e5\u5b8c\u6210"

    goto :goto_11a

    :cond_10d
    const-string v4, "\u68c0\u67e5\u66f4\u65b0"

    invoke-virtual {v0, v4}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_118

    const-string v0, "\u6b63\u5728\u68c0\u67e5\u66f4\u65b0"

    goto :goto_11a

    :cond_118
    const-string v0, "\u6b63\u5728\u68c0\u67e5\u672c\u5730\u8d44\u6e90"

    .line 608
    :goto_11a
    iget-boolean v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->online:Z

    if-eqz v4, :cond_121

    const-string v4, "\u5b8c\u6574\u8d44\u6e90\u4f1a\u7ee7\u7eed\u590d\u7528"

    goto :goto_123

    :cond_121
    const-string v4, "\u79bb\u7ebf\u4f7f\u7528\u672c\u5730\u8d44\u6e90\uff0c\u4e0d\u68c0\u67e5\u8fdc\u7a0b\u66f4\u65b0"

    :goto_123
    cmp-long v5, p5, v16

    if-lez v5, :cond_129

    .line 609
    sget-object v2, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->FILES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    :cond_129
    move-object v11, v2

    move-object v5, v4

    move-wide v12, v9

    move-object v4, v0

    goto :goto_137

    .line 604
    :cond_12e
    :goto_12e
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->DEPLOYING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v2, "\u6b63\u5728\u5b89\u88c5\u8d44\u6e90"

    .line 605
    const-string v3, "\u6b63\u5728\u4fdd\u5b58\u5df2\u9a8c\u8bc1\u7684\u6587\u4ef6\uff0c\u8bf7\u7a0d\u5019"

    sget-object v4, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->BYTES:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    goto :goto_d0

    .line 611
    :goto_137
    iget-boolean v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    if-eqz v0, :cond_13c

    return-void

    .line 612
    :cond_13c
    new-instance v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    const-string v14, ""

    const/4 v15, 0x0

    move-wide/from16 v9, p5

    invoke-direct/range {v2 .. v15}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V

    iput-object v2, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    .line 613
    monitor-enter p0

    .line 614
    :try_start_149
    iget-boolean v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paintQueued:Z

    if-eqz v0, :cond_14f

    monitor-exit p0

    return-void

    :cond_14f
    const/4 v0, 0x1

    iput-boolean v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paintQueued:Z

    .line 615
    invoke-static {}, Landroid/os/SystemClock;->uptimeMillis()J

    move-result-wide v2

    iget-wide v4, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->lastPaint:J

    sub-long/2addr v2, v4

    const-wide/16 v4, 0xa0

    sub-long/2addr v4, v2

    const-wide/16 v2, 0x0

    invoke-static {v2, v3, v4, v5}, Ljava/lang/Math;->max(JJ)J

    move-result-wide v2

    .line 616
    iget-object v0, v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->main:Landroid/os/Handler;

    new-instance v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;

    invoke-direct {v4, v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$7;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;)V

    invoke-virtual {v0, v4, v2, v3}, Landroid/os/Handler;->postDelayed(Ljava/lang/Runnable;J)Z

    .line 622
    monitor-exit p0

    return-void

    :catchall_16e
    move-exception v0

    monitor-exit p0
    :try_end_170
    .catchall {:try_start_149 .. :try_end_170} :catchall_16e

    throw v0
.end method

.method readyState()Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;
    .registers 16

    .line 480
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->releaseNotice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    if-eqz v0, :cond_24

    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->UPDATE_AVAILABLE:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    new-instance v1, Ljava/lang/StringBuilder;

    const-string v2, "V"

    invoke-direct {v1, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->releaseNotice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    iget-object v2, v2, Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;->versionName:Ljava/lang/String;

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v2, " \u00b7 GitHub / Telegram"

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    const-string v2, "\u6709\u65b0\u7684\u5e94\u7528\u7248\u672c"

    invoke-static {v0, v2, v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    return-object v0

    .line 482
    :cond_24
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    if-eqz v0, :cond_48

    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->UPDATE_AVAILABLE:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    new-instance v1, Ljava/lang/StringBuilder;

    const-string v2, "\u53ef\u66f4\u65b0\u81f3 "

    invoke-direct {v1, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    iget-object v2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    iget-object v2, v2, Lorg/efootballrevival/bootstrap/ApkUpdater$Info;->versionName:Ljava/lang/String;

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v2, "\uff0c\u4e5f\u53ef\u4ee5\u5148\u8fdb\u5165\u6e38\u620f"

    invoke-virtual {v1, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v1}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    const-string v2, "\u53d1\u73b0\u5e94\u7528\u66f4\u65b0"

    invoke-static {v0, v2, v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    return-object v0

    .line 484
    :cond_48
    new-instance v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    sget-object v2, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->READY:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    sget-object v10, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->NONE:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    const-string v13, ""

    const/4 v14, 0x1

    const-string v3, "\u8d44\u6e90\u5df2\u5c31\u7eea"

    const-string v4, "\u6b63\u5728\u8fdb\u5165\u6e38\u620f\u2026"

    const-string v5, ""

    const-wide/16 v6, 0x1

    const-wide/16 v8, 0x1

    const-wide/16 v11, 0x0

    invoke-direct/range {v1 .. v14}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V

    return-object v1
.end method

.method declared-synchronized resetSpeed()V
    .registers 3

    monitor-enter p0

    const-wide/16 v0, 0x0

    .line 624
    :try_start_3
    iput-wide v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTime:J

    iput-wide v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedBytes:J

    const-string v0, ""

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->speedTask:Ljava/lang/String;

    const-wide/16 v0, 0x0

    iput-wide v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->measuredSpeed:D
    :try_end_f
    .catchall {:try_start_3 .. :try_end_f} :catchall_11

    monitor-exit p0

    return-void

    :catchall_11
    move-exception v0

    :try_start_12
    monitor-exit p0
    :try_end_13
    .catchall {:try_start_12 .. :try_end_13} :catchall_11

    throw v0
.end method

.method resourceFailure(Ljava/io/IOException;)V
    .registers 4

    .line 464
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->deactivate()V

    .line 465
    invoke-static {}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->deactivate()V

    const/4 v0, 0x0

    .line 466
    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    const/4 v1, 0x1

    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->entering:Z

    .line 467
    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->passNextLaunch:Z

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->enterAfterPause:Z

    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    .line 468
    invoke-virtual {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->failure(Ljava/lang/Exception;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object p1

    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    return-void
.end method

.method startResources(Landroid/content/Context;)V
    .registers 5

    .line 237
    iget-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    if-eqz v0, :cond_5

    return-void

    .line 238
    :cond_5
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->deactivate()V

    .line 239
    invoke-static {}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->deactivate()V

    const/4 v0, 0x0

    .line 240
    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->awaitingProfile:Z

    .line 241
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->application:Landroid/content/Context;

    sget-object v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->task:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    const/4 v1, 0x1

    .line 242
    iput-boolean v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->running:Z

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->pauseRequested:Z

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourcesReady:Z

    .line 243
    sget-object v1, Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;->NOT_CHECKED:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceConnection:Lorg/efootballrevival/bootstrap/BootstrapScreen$ResourceConnection;

    const/4 v1, 0x0

    .line 244
    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->installer:Lorg/efootballrevival/bootstrap/ResourceInstaller;

    iput-boolean v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->preparingProfile:Z

    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->offeredUpdate:Lorg/efootballrevival/bootstrap/ApkUpdater$Info;

    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->releaseNotice:Lorg/efootballrevival/bootstrap/UpdateChannel$ReleaseNotice;

    iput-object v1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->downloadedApk:Ljava/io/File;

    .line 245
    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resetSpeed()V

    .line 246
    sget-object v0, Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;->CHECKING:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    const-string v1, "\u6b63\u5728\u68c0\u67e5\u672c\u5730\u8d44\u6e90"

    const-string v2, "\u5df2\u5b8c\u6210\u7684\u5185\u5bb9\u4f1a\u4fdd\u7559"

    invoke-static {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->state:Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    invoke-virtual {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->paint()V

    .line 247
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->worker:Ljava/util/concurrent/ExecutorService;

    new-instance v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;

    invoke-direct {v1, p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator$2;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;Landroid/content/Context;)V

    invoke-interface {v0, v1}, Ljava/util/concurrent/ExecutorService;->execute(Ljava/lang/Runnable;)V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$State.smali
--- BEGIN SMALI ---
.class final Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x1a
    name = "State"
.end annotation


# instance fields
.field final complete:Z

.field final done:J

.field final error:Ljava/lang/String;

.field final message:Ljava/lang/String;

.field final speed:D

.field final stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

.field final task:Ljava/lang/String;

.field final title:Ljava/lang/String;

.field final total:J

.field final unit:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;


# direct methods
.method constructor <init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V
    .registers 14

    .line 148
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    .line 149
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->stage:Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;

    iput-object p2, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->title:Ljava/lang/String;

    iput-object p3, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->message:Ljava/lang/String;

    iput-object p4, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->task:Ljava/lang/String;

    .line 150
    iput-wide p5, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->done:J

    iput-wide p7, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->total:J

    iput-object p9, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->unit:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    iput-wide p10, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->speed:D

    .line 151
    iput-object p12, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->error:Ljava/lang/String;

    iput-boolean p13, p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;->complete:Z

    return-void
.end method

.method static note(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;
    .registers 17

    .line 154
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;

    sget-object v9, Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;->NONE:Lorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;

    const-string v12, ""

    const/4 v13, 0x0

    const-string v4, ""

    const-wide/16 v5, 0x0

    const-wide/16 v7, 0x0

    const-wide/16 v10, 0x0

    move-object v1, p0

    move-object v2, p1

    move-object/from16 v3, p2

    invoke-direct/range {v0 .. v13}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;-><init>(Lorg/efootballrevival/bootstrap/BootstrapScreen$Stage;Ljava/lang/String;Ljava/lang/String;Ljava/lang/String;JJLorg/efootballrevival/bootstrap/BootstrapScreen$ProgressUnit;DLjava/lang/String;Z)V

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap$Task.smali
--- BEGIN SMALI ---
.class final enum Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;
.super Ljava/lang/Enum;
.source "ResourceBootstrap.java"


# annotations
.annotation system Ldalvik/annotation/EnclosingClass;
    value = Lorg/efootballrevival/bootstrap/ResourceBootstrap;
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x401a
    name = "Task"
.end annotation

.annotation system Ldalvik/annotation/Signature;
    value = {
        "Ljava/lang/Enum<",
        "Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;",
        ">;"
    }
.end annotation


# static fields
.field private static final synthetic $VALUES:[Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

.field public static final enum APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

.field public static final enum RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;


# direct methods
.method private static synthetic $values()[Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;
    .registers 2

    .line 139
    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    sget-object v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    filled-new-array {v0, v1}, [Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    move-result-object v0

    return-object v0
.end method

.method static constructor <clinit>()V
    .registers 3

    .line 139
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    const-string v1, "RESOURCES"

    const/4 v2, 0x0

    invoke-direct {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;-><init>(Ljava/lang/String;I)V

    sput-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->RESOURCES:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    const-string v1, "APK"

    const/4 v2, 0x1

    invoke-direct {v0, v1, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;-><init>(Ljava/lang/String;I)V

    sput-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->APK:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    invoke-static {}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->$values()[Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    move-result-object v0

    sput-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->$VALUES:[Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    return-void
.end method

.method private constructor <init>(Ljava/lang/String;I)V
    .registers 3
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x1000,
            0x1000
        }
        names = {
            null,
            null
        }
    .end annotation

    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 139
    invoke-direct {p0, p1, p2}, Ljava/lang/Enum;-><init>(Ljava/lang/String;I)V

    return-void
.end method

.method public static valueOf(Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;
    .registers 2
    .annotation system Ldalvik/annotation/MethodParameters;
        accessFlags = {
            0x8000
        }
        names = {
            null
        }
    .end annotation

    .line 139
    const-class v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    invoke-static {v0, p0}, Ljava/lang/Enum;->valueOf(Ljava/lang/Class;Ljava/lang/String;)Ljava/lang/Enum;

    move-result-object p0

    check-cast p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    return-object p0
.end method

.method public static values()[Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;
    .registers 1

    .line 139
    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->$VALUES:[Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    invoke-virtual {v0}, [Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;->clone()Ljava/lang/Object;

    move-result-object v0

    check-cast v0, [Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/ResourceBootstrap.smali
--- BEGIN SMALI ---
.class public final Lorg/efootballrevival/bootstrap/ResourceBootstrap;
.super Ljava/lang/Object;
.source "ResourceBootstrap.java"


# annotations
.annotation system Ldalvik/annotation/MemberClasses;
    value = {
        Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;,
        Lorg/efootballrevival/bootstrap/ResourceBootstrap$State;,
        Lorg/efootballrevival/bootstrap/ResourceBootstrap$Task;
    }
.end annotation


# static fields
.field private static final COORDINATOR:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

.field private static storageScheduled:Z


# direct methods
.method static constructor <clinit>()V
    .registers 2

    .line 36
    new-instance v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    const/4 v1, 0x0

    invoke-direct {v0, v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;-><init>(Lorg/efootballrevival/bootstrap/ResourceBootstrap$1;)V

    sput-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->COORDINATOR:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    return-void
.end method

.method private constructor <init>()V
    .registers 1

    .line 37
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method

.method static synthetic access$100(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;
    .registers 2
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 35
    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAsset(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;

    move-result-object p0

    return-object p0
.end method

.method static synthetic access$200(Landroid/content/Context;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    .registers 2
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 35
    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadManifest(Landroid/content/Context;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p0

    return-object p0
.end method

.method static synthetic access$300(Landroid/content/Context;)Z
    .registers 1

    .line 35
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->hasInternet(Landroid/content/Context;)Z

    move-result p0

    return p0
.end method

.method static synthetic access$400(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    .registers 1
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 35
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadInstalledSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p0

    return-object p0
.end method

.method static synthetic access$500(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Z
    .registers 2

    .line 35
    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->hasEntry(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Z

    move-result p0

    return p0
.end method

.method static synthetic access$600(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;
    .registers 1
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 35
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->loadManagedHistory(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;

    move-result-object p0

    return-object p0
.end method

.method static synthetic access$700(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 35
    invoke-static {p0, p1, p2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->activateHotUpdate(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V

    return-void
.end method

.method private static activateHotUpdate(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)V
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 691
    invoke-static {p0, p1, p2}, Lorg/efootballrevival/bootstrap/PatchProfiles;->activeManifest(Landroid/content/Context;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p1

    .line 692
    const-string p2, "Download/efootxi-update/native-login.json"

    invoke-static {p1, p2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->hasEntry(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Z

    move-result p2

    .line 693
    invoke-virtual {p0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v0

    const/4 v1, 0x0

    if-eqz p2, :cond_18

    .line 694
    const-string v2, "gateway-release/work/templates/CMD_LOGIN_LIVEDATA.json"

    invoke-static {p0, v2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAsset(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;

    move-result-object v2

    goto :goto_19

    :cond_18
    move-object v2, v1

    :goto_19
    if-eqz p2, :cond_21

    .line 695
    const-string p2, "resource-bootstrap/seeds/Download/version.bin"

    invoke-static {p0, p2}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAssetBytes(Landroid/content/Context;Ljava/lang/String;)[B

    move-result-object v1

    .line 693
    :cond_21
    invoke-static {v0, p1, v2, v1}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->activate(Ljava/io/File;Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;[B)V

    return-void
.end method

.method public static gameAssets(Landroid/app/Activity;)Landroid/content/res/AssetManager;
    .registers 4

    .line 60
    :try_start_0
    invoke-virtual {p0}, Landroid/app/Activity;->getFilesDir()Ljava/io/File;

    move-result-object v0

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->requireUniformSelection(Ljava/io/File;)Z

    move-result v0

    if-eqz v0, :cond_d

    invoke-static {}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->prepareNativeVisuals()V

    .line 61
    :cond_d
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/HotUpdateAudio;->gameAssets(Landroid/app/Activity;)Landroid/content/res/AssetManager;

    move-result-object v0

    .line 62
    invoke-virtual {p0}, Landroid/app/Activity;->getApplicationContext()Landroid/content/Context;

    move-result-object v1

    invoke-static {v1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->reportStorage(Landroid/content/Context;)V
    :try_end_18
    .catch Ljava/io/IOException; {:try_start_0 .. :try_end_18} :catch_19

    return-object v0

    :catch_19
    move-exception v0

    .line 65
    const-string v1, "EFOOTXI_HOT_UPDATE"

    const-string v2, "External resources unavailable at game startup"

    invoke-static {v1, v2, v0}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    .line 66
    sget-object v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->COORDINATOR:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v1, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceFailure(Ljava/io/IOException;)V

    .line 69
    new-instance v0, Landroid/content/Intent;

    invoke-direct {v0}, Landroid/content/Intent;-><init>()V

    invoke-virtual {p0}, Landroid/app/Activity;->getPackageName()Ljava/lang/String;

    move-result-object v1

    const-string v2, "org.efootballrevival.runtimeprobe.GatewayBootActivity"

    invoke-virtual {v0, v1, v2}, Landroid/content/Intent;->setClassName(Ljava/lang/String;Ljava/lang/String;)Landroid/content/Intent;

    move-result-object v0

    const/high16 v1, 0x4000000

    .line 71
    invoke-virtual {v0, v1}, Landroid/content/Intent;->addFlags(I)Landroid/content/Intent;

    move-result-object v0

    .line 69
    invoke-virtual {p0, v0}, Landroid/app/Activity;->startActivity(Landroid/content/Intent;)V

    .line 72
    invoke-virtual {p0}, Landroid/app/Activity;->finish()V

    .line 73
    invoke-virtual {p0}, Landroid/app/Activity;->getAssets()Landroid/content/res/AssetManager;

    move-result-object p0

    return-object p0
.end method

.method private static hasEntry(Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;Ljava/lang/String;)Z
    .registers 3

    .line 686
    iget-object p0, p0, Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;->entries:Ljava/util/List;

    invoke-interface {p0}, Ljava/util/List;->iterator()Ljava/util/Iterator;

    move-result-object p0

    :cond_6
    invoke-interface {p0}, Ljava/util/Iterator;->hasNext()Z

    move-result v0

    if-eqz v0, :cond_1c

    invoke-interface {p0}, Ljava/util/Iterator;->next()Ljava/lang/Object;

    move-result-object v0

    check-cast v0, Lorg/efootballrevival/bootstrap/ResourceInstaller$Entry;

    iget-object v0, v0, Lorg/efootballrevival/bootstrap/ResourceInstaller$Entry;->path:Ljava/lang/String;

    invoke-virtual {v0, p1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_6

    const/4 p0, 0x1

    return p0

    :cond_1c
    const/4 p0, 0x0

    return p0
.end method

.method private static hasInternet(Landroid/content/Context;)Z
    .registers 4

    const/4 v0, 0x0

    .line 699
    :try_start_1
    const-string v1, "connectivity"

    invoke-virtual {p0, v1}, Landroid/content/Context;->getSystemService(Ljava/lang/String;)Ljava/lang/Object;

    move-result-object p0

    check-cast p0, Landroid/net/ConnectivityManager;

    const/4 v1, 0x0

    if-nez p0, :cond_e

    move-object v2, v1

    goto :goto_12

    .line 700
    :cond_e
    invoke-virtual {p0}, Landroid/net/ConnectivityManager;->getActiveNetwork()Landroid/net/Network;

    move-result-object v2

    :goto_12
    if-nez v2, :cond_15

    goto :goto_19

    .line 701
    :cond_15
    invoke-virtual {p0, v2}, Landroid/net/ConnectivityManager;->getNetworkCapabilities(Landroid/net/Network;)Landroid/net/NetworkCapabilities;

    move-result-object v1

    :goto_19
    if-eqz v1, :cond_25

    const/16 p0, 0xc

    .line 704
    invoke-virtual {v1, p0}, Landroid/net/NetworkCapabilities;->hasCapability(I)Z

    move-result p0
    :try_end_21
    .catch Ljava/lang/RuntimeException; {:try_start_1 .. :try_end_21} :catch_25

    if-eqz p0, :cond_25

    const/4 p0, 0x1

    return p0

    :catch_25
    :cond_25
    return v0
.end method

.method public static intercept(Landroid/app/Activity;)Z
    .registers 4

    .line 40
    invoke-static {}, Landroid/os/Looper;->myLooper()Landroid/os/Looper;

    move-result-object v0

    invoke-static {}, Landroid/os/Looper;->getMainLooper()Landroid/os/Looper;

    move-result-object v1

    if-ne v0, v1, :cond_39

    .line 41
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/LanIdentityNotice;->install(Landroid/app/Activity;)V

    .line 42
    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->COORDINATOR:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    iget-boolean v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->passNextLaunch:Z

    if-eqz v1, :cond_32

    const/4 v1, 0x0

    .line 43
    iput-boolean v1, v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->passNextLaunch:Z

    .line 45
    :try_start_16
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->requireReady()V

    .line 46
    invoke-static {}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->prepareNativeVisuals()V

    .line 47
    invoke-static {p0}, Lorg/efootballrevival/bootstrap/HotUpdateAudio;->prepare(Landroid/app/Activity;)V

    .line 48
    invoke-static {}, Lorg/efootballrevival/bootstrap/HotUpdateNames;->prepare()V

    .line 49
    invoke-virtual {p0}, Landroid/app/Activity;->getWindow()Landroid/view/Window;

    move-result-object v0

    const/16 v2, 0x80

    invoke-virtual {v0, v2}, Landroid/view/Window;->clearFlags(I)V
    :try_end_2b
    .catch Ljava/io/IOException; {:try_start_16 .. :try_end_2b} :catch_2c

    return v1

    :catch_2c
    move-exception v0

    .line 51
    sget-object v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->COORDINATOR:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v1, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->resourceFailure(Ljava/io/IOException;)V

    .line 53
    :cond_32
    sget-object v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->COORDINATOR:Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;

    invoke-virtual {v0, p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$Coordinator;->attach(Landroid/app/Activity;)V

    const/4 p0, 0x1

    return p0

    .line 40
    :cond_39
    new-instance p0, Ljava/lang/IllegalStateException;

    const-string v0, "Main thread required"

    invoke-direct {p0, v0}, Ljava/lang/IllegalStateException;-><init>(Ljava/lang/String;)V

    throw p0
.end method

.method static synthetic lambda$reportStorage$0(Ljava/nio/file/Path;)Lorg/efootballrevival/bootstrap/InstallFootprint$Blocks;
    .registers 8
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 100
    :try_start_0
    invoke-interface {p0}, Ljava/nio/file/Path;->toString()Ljava/lang/String;

    move-result-object p0

    invoke-static {p0}, Landroid/system/Os;->lstat(Ljava/lang/String;)Landroid/system/StructStat;

    move-result-object p0

    .line 101
    new-instance v0, Lorg/efootballrevival/bootstrap/InstallFootprint$Blocks;

    iget-wide v1, p0, Landroid/system/StructStat;->st_blocks:J

    const-wide/16 v3, 0x200

    mul-long/2addr v1, v3

    .line 102
    iget-wide v3, p0, Landroid/system/StructStat;->st_nlink:J

    const-wide/16 v5, 0x1

    cmp-long v3, v3, v5

    if-lez v3, :cond_30

    new-instance v3, Ljava/lang/StringBuilder;

    invoke-direct {v3}, Ljava/lang/StringBuilder;-><init>()V

    iget-wide v4, p0, Landroid/system/StructStat;->st_dev:J

    invoke-virtual {v3, v4, v5}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    const-string v4, ":"

    invoke-virtual {v3, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    iget-wide v4, p0, Landroid/system/StructStat;->st_ino:J

    invoke-virtual {v3, v4, v5}, Ljava/lang/StringBuilder;->append(J)Ljava/lang/StringBuilder;

    invoke-virtual {v3}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    goto :goto_31

    :cond_30
    const/4 p0, 0x0

    :goto_31
    invoke-direct {v0, v1, v2, p0}, Lorg/efootballrevival/bootstrap/InstallFootprint$Blocks;-><init>(JLjava/lang/String;)V
    :try_end_34
    .catch Landroid/system/ErrnoException; {:try_start_0 .. :try_end_34} :catch_35

    return-object v0

    :catch_35
    move-exception p0

    .line 103
    new-instance v0, Ljava/io/IOException;

    invoke-direct {v0, p0}, Ljava/io/IOException;-><init>(Ljava/lang/Throwable;)V

    throw v0
.end method

.method static synthetic lambda$reportStorage$1(Landroid/content/Context;)V
    .registers 9

    .line 86
    const-string v1, "EFOOTXI_STORAGE"

    const/16 v0, 0xa

    :try_start_4
    invoke-static {v0}, Landroid/os/Process;->setThreadPriority(I)V

    .line 87
    const-class v0, Landroid/app/usage/StorageStatsManager;

    .line 88
    invoke-virtual {p0, v0}, Landroid/content/Context;->getSystemService(Ljava/lang/Class;)Ljava/lang/Object;

    move-result-object v0

    check-cast v0, Landroid/app/usage/StorageStatsManager;

    if-nez v0, :cond_12

    goto :goto_7b

    .line 90
    :cond_12
    invoke-virtual {p0}, Landroid/content/Context;->getApplicationInfo()Landroid/content/pm/ApplicationInfo;

    move-result-object v2

    iget-object v2, v2, Landroid/content/pm/ApplicationInfo;->storageUuid:Ljava/util/UUID;

    if-nez v2, :cond_1c

    .line 92
    sget-object v2, Landroid/os/storage/StorageManager;->UUID_DEFAULT:Ljava/util/UUID;

    .line 93
    :cond_1c
    invoke-virtual {p0}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v3

    invoke-static {}, Landroid/os/Process;->myUserHandle()Landroid/os/UserHandle;

    move-result-object v4

    .line 91
    invoke-virtual {v0, v2, v3, v4}, Landroid/app/usage/StorageStatsManager;->queryStatsForPackage(Ljava/util/UUID;Ljava/lang/String;Landroid/os/UserHandle;)Landroid/app/usage/StorageStats;

    move-result-object v0

    .line 95
    invoke-virtual {v0}, Landroid/app/usage/StorageStats;->getAppBytes()J

    move-result-wide v2

    invoke-virtual {v0}, Landroid/app/usage/StorageStats;->getDataBytes()J

    move-result-wide v4

    invoke-virtual {v0}, Landroid/app/usage/StorageStats;->getCacheBytes()J

    move-result-wide v6

    .line 94
    invoke-static/range {v2 .. v7}, Lorg/efootballrevival/bootstrap/InstallFootprint;->totals(JJJ)Ljava/lang/String;

    move-result-object v2

    invoke-static {v1, v2}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    .line 96
    invoke-virtual {p0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v2

    .line 98
    invoke-static {v2}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade;->committedPaths(Ljava/io/File;)Ljava/util/Set;

    move-result-object v3

    invoke-static {p0}, Lorg/efootballrevival/bootstrap/GatewayGuard;->currentFiles(Landroid/content/Context;)Ljava/util/Set;

    move-result-object p0

    new-instance v4, Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda0;

    invoke-direct {v4}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda0;-><init>()V

    .line 97
    invoke-static {v2, v3, p0, v4}, Lorg/efootballrevival/bootstrap/InstallFootprint;->inspect(Ljava/io/File;Ljava/util/Set;Ljava/util/Set;Lorg/efootballrevival/bootstrap/InstallFootprint$Allocation;)Lorg/efootballrevival/bootstrap/InstallFootprint;

    move-result-object p0

    .line 105
    invoke-virtual {v0}, Landroid/app/usage/StorageStats;->getDataBytes()J

    move-result-wide v2

    invoke-virtual {v0}, Landroid/app/usage/StorageStats;->getCacheBytes()J

    move-result-wide v4

    invoke-virtual {p0, v2, v3, v4, v5}, Lorg/efootballrevival/bootstrap/InstallFootprint;->details(JJ)Ljava/lang/String;

    move-result-object p0

    invoke-static {v1, p0}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I
    :try_end_5f
    .catch Ljava/lang/Exception; {:try_start_4 .. :try_end_5f} :catch_60

    return-void

    :catch_60
    move-exception v0

    move-object p0, v0

    .line 107
    new-instance v0, Ljava/lang/StringBuilder;

    const-string v2, "Storage accounting unavailable: "

    invoke-direct {v0, v2}, Ljava/lang/StringBuilder;-><init>(Ljava/lang/String;)V

    invoke-virtual {p0}, Ljava/lang/Object;->getClass()Ljava/lang/Class;

    move-result-object p0

    invoke-virtual {p0}, Ljava/lang/Class;->getSimpleName()Ljava/lang/String;

    move-result-object p0

    invoke-virtual {v0, p0}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v0}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object p0

    invoke-static {v1, p0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;)I

    :goto_7b
    return-void
.end method

.method private static loadInstalledSource(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 675
    :try_start_0
    const-string v0, "resource-bootstrap/r2001-installed-manifest.json"

    invoke-static {p0, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAssetBytes(Landroid/content/Context;Ljava/lang/String;)[B

    move-result-object p0

    const/4 v0, 0x0

    invoke-static {p0, v0}, Lorg/efootballrevival/bootstrap/UpdateChannel;->parseManifest([BZ)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p0
    :try_end_b
    .catch Ljava/lang/Exception; {:try_start_0 .. :try_end_b} :catch_c

    return-object p0

    :catch_c
    move-exception p0

    .line 678
    new-instance v0, Ljava/io/IOException;

    const-string v1, "\u65e0\u6cd5\u6838\u5b9e\u5df2\u5b89\u88c5\u8d44\u6e90\u7684\u539f\u59cb\u6e05\u5355"

    invoke-direct {v0, v1, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v0
.end method

.method private static loadManagedHistory(Landroid/content/Context;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;
    .registers 2
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 683
    const-string v0, "resource-bootstrap/legacy-managed.json"

    invoke-static {p0, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAssetBytes(Landroid/content/Context;Ljava/lang/String;)[B

    move-result-object v0

    invoke-virtual {p0}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object p0

    invoke-static {v0, p0}, Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;->parse([BLjava/lang/String;)Lorg/efootballrevival/bootstrap/ManagedResourceUpgrade$History;

    move-result-object p0

    return-object p0
.end method

.method private static loadManifest(Landroid/content/Context;Z)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    .line 670
    const-string v0, "resource-bootstrap/manifest.json"

    invoke-static {p0, v0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAsset(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;

    move-result-object p0

    sget-object v0, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-virtual {p0, v0}, Ljava/lang/String;->getBytes(Ljava/nio/charset/Charset;)[B

    move-result-object p0

    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/UpdateChannel;->parseManifest([BZ)Lorg/efootballrevival/bootstrap/ResourceInstaller$Manifest;

    move-result-object p0

    return-object p0
.end method

.method private static prepareNativeVisuals()V
    .registers 7
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 119
    invoke-static {}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->nativeVisualPaks()[Ljava/io/File;

    move-result-object v0

    .line 120
    invoke-static {}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->hasUniformArchive()Z

    move-result v1

    const/4 v2, 0x3

    if-eqz v1, :cond_17

    array-length v1, v0

    if-ne v1, v2, :cond_f

    goto :goto_17

    .line 121
    :cond_f
    new-instance v0, Ljava/io/IOException;

    const-string v1, "\u7f3a\u5c11\u5f53\u524d\u4e3b\u9898\u7684\u5b8c\u6574\u89c6\u89c9\u5bb9\u5668"

    invoke-direct {v0, v1}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v0

    .line 122
    :cond_17
    :goto_17
    const-string v1, "EFOOTXI_VISUAL_COMMON"

    const-string v3, "EFOOTXI_VISUAL_THEME"

    const-string v4, "EFOOTXI_VISUAL_CLUBS"

    filled-new-array {v4, v1, v3}, [Ljava/lang/String;

    move-result-object v1

    const/4 v3, 0x0

    :goto_22
    if-ge v3, v2, :cond_8e

    .line 125
    :try_start_24
    array-length v4, v0

    if-nez v4, :cond_2d

    aget-object v4, v1, v3

    invoke-static {v4}, Landroid/system/Os;->unsetenv(Ljava/lang/String;)V

    goto :goto_69

    .line 127
    :cond_2d
    aget-object v4, v0, v3

    invoke-virtual {v4}, Ljava/io/File;->getAbsolutePath()Ljava/lang/String;

    move-result-object v4

    .line 128
    invoke-static {v4}, Lorg/efootballrevival/bootstrap/OfflineAssetPacks;->validateMountPath(Ljava/lang/String;)V

    .line 129
    aget-object v5, v1, v3

    const/4 v6, 0x1

    invoke-static {v5, v4, v6}, Landroid/system/Os;->setenv(Ljava/lang/String;Ljava/lang/String;Z)V

    .line 130
    aget-object v5, v1, v3

    invoke-static {v5}, Landroid/system/Os;->getenv(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v5

    invoke-virtual {v4, v5}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v4

    if-eqz v4, :cond_6c

    .line 131
    const-string v4, "EFOOTXI_HOT_UPDATE"

    new-instance v5, Ljava/lang/StringBuilder;

    invoke-direct {v5}, Ljava/lang/StringBuilder;-><init>()V

    aget-object v6, v1, v3

    invoke-virtual {v5, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    const-string v6, " prepared "

    invoke-virtual {v5, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    aget-object v6, v0, v3

    invoke-virtual {v6}, Ljava/io/File;->getName()Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v5, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v5}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v5

    invoke-static {v4, v5}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    :goto_69
    add-int/lit8 v3, v3, 0x1

    goto :goto_22

    .line 130
    :cond_6c
    new-instance v0, Ljava/io/IOException;

    new-instance v2, Ljava/lang/StringBuilder;

    invoke-direct {v2}, Ljava/lang/StringBuilder;-><init>()V

    const-string v4, "\u89c6\u89c9\u8def\u5f84\u672a\u751f\u6548\uff1a"

    invoke-virtual {v2, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    aget-object v1, v1, v3

    invoke-virtual {v2, v1}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v1

    invoke-direct {v0, v1}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v0
    :try_end_85
    .catch Landroid/system/ErrnoException; {:try_start_24 .. :try_end_85} :catch_85

    :catch_85
    move-exception v0

    .line 135
    new-instance v1, Ljava/io/IOException;

    const-string v2, "\u65e0\u6cd5\u51c6\u5907\u539f\u751f\u89c6\u89c9\u8d44\u6e90"

    invoke-direct {v1, v2, v0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v1

    :cond_8e
    return-void
.end method

.method private static readAsset(Landroid/content/Context;Ljava/lang/String;)Ljava/lang/String;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 708
    new-instance v0, Ljava/lang/String;

    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->readAssetBytes(Landroid/content/Context;Ljava/lang/String;)[B

    move-result-object p0

    sget-object p1, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-direct {v0, p0, p1}, Ljava/lang/String;-><init>([BLjava/nio/charset/Charset;)V

    return-object v0
.end method

.method private static readAssetBytes(Landroid/content/Context;Ljava/lang/String;)[B
    .registers 2
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 711
    invoke-virtual {p0}, Landroid/content/Context;->getAssets()Landroid/content/res/AssetManager;

    move-result-object p0

    invoke-virtual {p0, p1}, Landroid/content/res/AssetManager;->open(Ljava/lang/String;)Ljava/io/InputStream;

    move-result-object p0

    .line 712
    :try_start_8
    invoke-static {p0, p1}, Lorg/efootballrevival/bootstrap/ResourceInstaller;->readBootstrapAsset(Ljava/io/InputStream;Ljava/lang/String;)[B

    move-result-object p1
    :try_end_c
    .catchall {:try_start_8 .. :try_end_c} :catchall_12

    if-eqz p0, :cond_11

    .line 713
    invoke-virtual {p0}, Ljava/io/InputStream;->close()V

    :cond_11
    return-object p1

    :catchall_12
    move-exception p1

    if-eqz p0, :cond_1d

    .line 711
    :try_start_15
    invoke-virtual {p0}, Ljava/io/InputStream;->close()V
    :try_end_18
    .catchall {:try_start_15 .. :try_end_18} :catchall_19

    goto :goto_1d

    :catchall_19
    move-exception p0

    invoke-virtual {p1, p0}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :cond_1d
    :goto_1d
    throw p1
.end method

.method private static declared-synchronized reportStorage(Landroid/content/Context;)V
    .registers 4

    const-class v0, Lorg/efootballrevival/bootstrap/ResourceBootstrap;

    monitor-enter v0

    .line 82
    :try_start_3
    sget-boolean v1, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->storageScheduled:Z
    :try_end_5
    .catchall {:try_start_3 .. :try_end_5} :catchall_2b

    if-nez v1, :cond_29

    if-nez p0, :cond_a

    goto :goto_29

    .line 84
    :cond_a
    :try_start_a
    new-instance v1, Ljava/lang/Thread;

    new-instance v2, Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda1;

    invoke-direct {v2, p0}, Lorg/efootballrevival/bootstrap/ResourceBootstrap$$ExternalSyntheticLambda1;-><init>(Landroid/content/Context;)V

    const-string p0, "efootxi-storage"

    invoke-direct {v1, v2, p0}, Ljava/lang/Thread;-><init>(Ljava/lang/Runnable;Ljava/lang/String;)V

    const/4 p0, 0x1

    .line 110
    invoke-virtual {v1, p0}, Ljava/lang/Thread;->setDaemon(Z)V

    .line 111
    invoke-virtual {v1}, Ljava/lang/Thread;->start()V

    .line 112
    sput-boolean p0, Lorg/efootballrevival/bootstrap/ResourceBootstrap;->storageScheduled:Z
    :try_end_1f
    .catch Ljava/lang/RuntimeException; {:try_start_a .. :try_end_1f} :catch_20
    .catchall {:try_start_a .. :try_end_1f} :catchall_2b

    goto :goto_27

    .line 114
    :catch_20
    :try_start_20
    const-string p0, "EFOOTXI_STORAGE"

    const-string v1, "Storage worker unavailable"

    invoke-static {p0, v1}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;)I
    :try_end_27
    .catchall {:try_start_20 .. :try_end_27} :catchall_2b

    .line 116
    :goto_27
    monitor-exit v0

    return-void

    .line 82
    :cond_29
    :goto_29
    monitor-exit v0

    return-void

    :catchall_2b
    move-exception p0

    :try_start_2c
    monitor-exit v0
    :try_end_2d
    .catchall {:try_start_2c .. :try_end_2d} :catchall_2b

    throw p0
.end method
--- END SMALI ---

### Class family: org/efootballrevival/bootstrap/GameProjectFiles

**DEX file:** classes8/org/efootballrevival/bootstrap/GameProjectFiles$1.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GameProjectFiles$1;
.super Ljava/lang/Object;
.source "GameProjectFiles.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ProjectFileInstaller$RootProvider;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GameProjectFiles;->prepare(Landroid/content/Context;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# instance fields
.field final synthetic val$context:Landroid/content/Context;


# direct methods
.method constructor <init>(Landroid/content/Context;)V
    .registers 2
    .annotation system Ldalvik/annotation/Signature;
        value = {
            "()V"
        }
    .end annotation

    .line 42
    iput-object p1, p0, Lorg/efootballrevival/bootstrap/GameProjectFiles$1;->val$context:Landroid/content/Context;

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public get()Ljava/io/File;
    .registers 3

    .line 43
    iget-object v0, p0, Lorg/efootballrevival/bootstrap/GameProjectFiles$1;->val$context:Landroid/content/Context;

    const/4 v1, 0x0

    invoke-virtual {v0, v1}, Landroid/content/Context;->getExternalFilesDir(Ljava/lang/String;)Ljava/io/File;

    move-result-object v0

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GameProjectFiles$2.smali
--- BEGIN SMALI ---
.class Lorg/efootballrevival/bootstrap/GameProjectFiles$2;
.super Ljava/lang/Object;
.source "GameProjectFiles.java"

# interfaces
.implements Lorg/efootballrevival/bootstrap/ProjectFileInstaller$Sleeper;


# annotations
.annotation system Ldalvik/annotation/EnclosingMethod;
    value = Lorg/efootballrevival/bootstrap/GameProjectFiles;->prepare(Landroid/content/Context;)V
.end annotation

.annotation system Ldalvik/annotation/InnerClass;
    accessFlags = 0x0
    name = null
.end annotation


# direct methods
.method constructor <init>()V
    .registers 1

    .line 44
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public sleep(J)V
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/InterruptedException;
        }
    .end annotation

    .line 45
    invoke-static {p1, p2}, Ljava/lang/Thread;->sleep(J)V

    return-void
.end method
--- END SMALI ---

**DEX file:** classes8/org/efootballrevival/bootstrap/GameProjectFiles.smali
--- BEGIN SMALI ---
.class public final Lorg/efootballrevival/bootstrap/GameProjectFiles;
.super Ljava/lang/Object;
.source "GameProjectFiles.java"


# static fields
.field private static final EXTERNAL_FILES_FLAG:Ljava/lang/String; = "com.epicgames.ue4.GameActivity.bUseExternalFilesDir"


# direct methods
.method private constructor <init>()V
    .registers 1

    .line 14
    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method

.method public static prepare(Landroid/content/Context;)V
    .registers 6
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    .line 18
    const-string v0, "B20 \u9879\u76ee\u6587\u4ef6\u51c6\u5907\u5931\u8d25 [engine-config]\uff1acom.epicgames.ue4.GameActivity.bUseExternalFilesDir"

    const-string v1, "B20 \u9879\u76ee\u6587\u4ef6\u51c6\u5907\u5931\u8d25 [asset-read]\uff1aUE4Game/PesMobile/PesMobile.uproject"

    :try_start_4
    invoke-virtual {p0}, Landroid/content/Context;->getAssets()Landroid/content/res/AssetManager;

    move-result-object v2

    const-string v3, "UE4Game/PesMobile/PesMobile.uproject"

    invoke-virtual {v2, v3}, Landroid/content/res/AssetManager;->open(Ljava/lang/String;)Ljava/io/InputStream;

    move-result-object v2
    :try_end_e
    .catch Ljava/io/IOException; {:try_start_4 .. :try_end_e} :catch_8c
    .catch Ljava/lang/SecurityException; {:try_start_4 .. :try_end_e} :catch_85

    .line 19
    :try_start_e
    invoke-static {v2}, Lorg/efootballrevival/bootstrap/ProjectFileInstaller;->readAsset(Ljava/io/InputStream;)[B

    move-result-object v3
    :try_end_12
    .catchall {:try_start_e .. :try_end_12} :catchall_79

    if-eqz v2, :cond_17

    .line 20
    :try_start_14
    invoke-virtual {v2}, Ljava/io/InputStream;->close()V
    :try_end_17
    .catch Ljava/io/IOException; {:try_start_14 .. :try_end_17} :catch_8c
    .catch Ljava/lang/SecurityException; {:try_start_14 .. :try_end_17} :catch_85

    .line 26
    :cond_17
    :try_start_17
    invoke-virtual {p0}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v1

    invoke-static {v1, v3}, Lorg/efootballrevival/bootstrap/ProjectFileInstaller;->install(Ljava/io/File;[B)Ljava/io/File;
    :try_end_1e
    .catch Ljava/lang/SecurityException; {:try_start_17 .. :try_end_1e} :catch_70

    .line 33
    :try_start_1e
    invoke-virtual {p0}, Landroid/content/Context;->getPackageManager()Landroid/content/pm/PackageManager;

    move-result-object v1

    .line 34
    invoke-virtual {p0}, Landroid/content/Context;->getPackageName()Ljava/lang/String;

    move-result-object v2

    const/16 v4, 0x80

    .line 33
    invoke-virtual {v1, v2, v4}, Landroid/content/pm/PackageManager;->getApplicationInfo(Ljava/lang/String;I)Landroid/content/pm/ApplicationInfo;

    move-result-object v1

    .line 35
    iget-object v2, v1, Landroid/content/pm/ApplicationInfo;->metaData:Landroid/os/Bundle;

    const/4 v4, 0x1

    if-eqz v2, :cond_39

    iget-object v1, v1, Landroid/content/pm/ApplicationInfo;->metaData:Landroid/os/Bundle;

    const-string v2, "com.epicgames.ue4.GameActivity.bUseExternalFilesDir"

    invoke-virtual {v1, v2, v4}, Landroid/os/Bundle;->getBoolean(Ljava/lang/String;Z)Z

    move-result v4
    :try_end_39
    .catch Landroid/content/pm/PackageManager$NameNotFoundException; {:try_start_1e .. :try_end_39} :catch_69
    .catch Ljava/lang/SecurityException; {:try_start_1e .. :try_end_39} :catch_62

    .line 42
    :cond_39
    :try_start_39
    new-instance v0, Lorg/efootballrevival/bootstrap/GameProjectFiles$1;

    invoke-direct {v0, p0}, Lorg/efootballrevival/bootstrap/GameProjectFiles$1;-><init>(Landroid/content/Context;)V

    new-instance p0, Lorg/efootballrevival/bootstrap/ProjectFileInstaller$FileOperations;

    invoke-direct {p0}, Lorg/efootballrevival/bootstrap/ProjectFileInstaller$FileOperations;-><init>()V

    new-instance v1, Lorg/efootballrevival/bootstrap/GameProjectFiles$2;

    invoke-direct {v1}, Lorg/efootballrevival/bootstrap/GameProjectFiles$2;-><init>()V

    invoke-static {v0, v3, p0, v1}, Lorg/efootballrevival/bootstrap/ProjectFileInstaller;->installWithRetry(Lorg/efootballrevival/bootstrap/ProjectFileInstaller$RootProvider;[BLorg/efootballrevival/bootstrap/ProjectFileInstaller$Operations;Lorg/efootballrevival/bootstrap/ProjectFileInstaller$Sleeper;)Ljava/io/File;
    :try_end_4b
    .catch Ljava/io/IOException; {:try_start_39 .. :try_end_4b} :catch_4c

    return-void

    :catch_4c
    move-exception p0

    if-nez v4, :cond_61

    .line 48
    invoke-static {}, Ljava/lang/Thread;->currentThread()Ljava/lang/Thread;

    move-result-object v0

    invoke-virtual {v0}, Ljava/lang/Thread;->isInterrupted()Z

    move-result v0

    if-nez v0, :cond_61

    .line 49
    const-string v0, "EFOOTXI_GATEWAY"

    const-string v1, "optional external project mirror unavailable"

    invoke-static {v0, v1, p0}, Landroid/util/Log;->w(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    return-void

    .line 48
    :cond_61
    throw p0

    :catch_62
    move-exception p0

    .line 39
    new-instance v1, Ljava/io/IOException;

    invoke-direct {v1, v0, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v1

    :catch_69
    move-exception p0

    .line 37
    new-instance v1, Ljava/io/IOException;

    invoke-direct {v1, v0, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v1

    :catch_70
    move-exception p0

    .line 28
    new-instance v0, Ljava/io/IOException;

    const-string v1, "B20 \u9879\u76ee\u6587\u4ef6\u51c6\u5907\u5931\u8d25 [internal-root]\uff1agetFilesDir"

    invoke-direct {v0, v1, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v0

    :catchall_79
    move-exception p0

    if-eqz v2, :cond_84

    .line 18
    :try_start_7c
    invoke-virtual {v2}, Ljava/io/InputStream;->close()V
    :try_end_7f
    .catchall {:try_start_7c .. :try_end_7f} :catchall_80

    goto :goto_84

    :catchall_80
    move-exception v0

    :try_start_81
    invoke-virtual {p0, v0}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :cond_84
    :goto_84
    throw p0
    :try_end_85
    .catch Ljava/io/IOException; {:try_start_81 .. :try_end_85} :catch_8c
    .catch Ljava/lang/SecurityException; {:try_start_81 .. :try_end_85} :catch_85

    :catch_85
    move-exception p0

    .line 23
    new-instance v0, Ljava/io/IOException;

    invoke-direct {v0, v1, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v0

    :catch_8c
    move-exception p0

    .line 21
    new-instance v0, Ljava/io/IOException;

    invoke-direct {v0, v1, p0}, Ljava/io/IOException;-><init>(Ljava/lang/String;Ljava/lang/Throwable;)V

    throw v0
.end method
--- END SMALI ---

### Class family: org/efootballrevival/runtimeprobe/EmbeddedGateway

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda0.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda0;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/util/concurrent/Callable;


# direct methods
.method public synthetic constructor <init>()V
    .registers 1

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public final call()Ljava/lang/Object;
    .registers 2

    invoke-static {}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->lambda$serve$1()Ljava/lang/String;

    move-result-object v0

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/util/concurrent/Callable;


# instance fields
.field public final synthetic f$0:Ljava/lang/String;

.field public final synthetic f$1:[B


# direct methods
.method public synthetic constructor <init>(Ljava/lang/String;[B)V
    .registers 3

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;->f$0:Ljava/lang/String;

    iput-object p2, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;->f$1:[B

    return-void
.end method


# virtual methods
.method public final call()Ljava/lang/Object;
    .registers 3

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;->f$0:Ljava/lang/String;

    iget-object v1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;->f$1:[B

    invoke-static {v0, v1}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->lambda$serve$2(Ljava/lang/String;[B)[B

    move-result-object v0

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda2.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda2;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/util/concurrent/Callable;


# instance fields
.field public final synthetic f$0:Ljava/io/File;


# direct methods
.method public synthetic constructor <init>(Ljava/io/File;)V
    .registers 2

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda2;->f$0:Ljava/io/File;

    return-void
.end method


# virtual methods
.method public final call()Ljava/lang/Object;
    .registers 2

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda2;->f$0:Ljava/io/File;

    invoke-static {v0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->lambda$ensureStarted$0(Ljava/io/File;)Ljava/lang/String;

    move-result-object v0

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda3.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda3;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/util/concurrent/Callable;


# direct methods
.method public synthetic constructor <init>()V
    .registers 1

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    return-void
.end method


# virtual methods
.method public final call()Ljava/lang/Object;
    .registers 2

    invoke-static {}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->lambda$exercise$3()[B

    move-result-object v0

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda4.smali
--- BEGIN SMALI ---
.class public final synthetic Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda4;
.super Ljava/lang/Object;
.source "D8$$SyntheticClass"

# interfaces
.implements Ljava/util/concurrent/Callable;


# instance fields
.field public final synthetic f$0:[B


# direct methods
.method public synthetic constructor <init>([B)V
    .registers 2

    invoke-direct {p0}, Ljava/lang/Object;-><init>()V

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda4;->f$0:[B

    return-void
.end method


# virtual methods
.method public final call()Ljava/lang/Object;
    .registers 2

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda4;->f$0:[B

    invoke-static {v0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->lambda$exercise$4([B)Ljava/lang/String;

    move-result-object v0

    return-object v0
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGateway.smali
--- BEGIN SMALI ---
.class public final Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;
.super Lfi/iki/elonen/NanoHTTPD;
.source "EmbeddedGateway.java"


# static fields
.field private static final MAX_BODY:I = 0x800000

.field private static final TAG:Ljava/lang/String; = "EFOOTBALL_GATEWAY"

.field private static instance:Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;


# instance fields
.field private final business:Ljava/util/concurrent/ExecutorService;

.field private final payload:Ljava/io/File;


# direct methods
.method private constructor <init>(Ljava/io/File;)V
    .registers 4

    const-string v0, "127.0.0.1"

    const/16 v1, 0x0

    invoke-direct {p0, v0, v1}, Lfi/iki/elonen/NanoHTTPD;-><init>(Ljava/lang/String;I)V

    invoke-static {}, Ljava/util/concurrent/Executors;->newSingleThreadExecutor()Ljava/util/concurrent/ExecutorService;

    move-result-object v0

    iput-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    iput-object p1, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->payload:Ljava/io/File;

    return-void
.end method

.method private static copyAsset(Landroid/content/Context;Ljava/lang/String;Ljava/io/File;)V
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    invoke-static {p0, p1, p2}, Lorg/efootballrevival/bootstrap/GatewayGuard;->copyAsset(Landroid/content/Context;Ljava/lang/String;Ljava/io/File;)V

    return-void
.end method

.method public static declared-synchronized ensureStarted(Landroid/content/Context;)V
    .registers 16
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    const-class v0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;

    monitor-enter v0

    :try_start_3
    sget-object v1, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->instance:Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;
    :try_end_5
    .catchall {:try_start_3 .. :try_end_5} :catchall_151

    if-eqz v1, :cond_9

    monitor-exit v0

    return-void

    :cond_9
    :try_start_9
    invoke-virtual {p0}, Landroid/content/Context;->getApplicationContext()Landroid/content/Context;

    move-result-object v1

    new-instance v2, Ljava/io/File;

    invoke-virtual {v1}, Landroid/content/Context;->getFilesDir()Ljava/io/File;

    move-result-object v3

    const-string v4, "embedded-gateway"

    invoke-direct {v2, v3, v4}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    invoke-virtual {v2}, Ljava/io/File;->isDirectory()Z

    move-result v3

    if-nez v3, :cond_2d

    invoke-virtual {v2}, Ljava/io/File;->mkdirs()Z

    move-result v3

    if-eqz v3, :cond_25

    goto :goto_2d

    :cond_25
    new-instance v3, Ljava/io/IOException;

    const-string v4, "gateway directory failed"

    invoke-direct {v3, v4}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v3

    :cond_2d
    :goto_2d
    invoke-static {v1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->readManifestBytes(Landroid/content/Context;)[B

    move-result-object v3

    new-instance v4, Lorg/json/JSONObject;

    new-instance v5, Ljava/lang/String;

    sget-object v6, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-direct {v5, v3, v6}, Ljava/lang/String;-><init>([BLjava/nio/charset/Charset;)V

    invoke-direct {v4, v5}, Lorg/json/JSONObject;-><init>(Ljava/lang/String;)V

    new-instance v5, Ljava/io/File;

    const-string v6, "installed-release.txt"

    invoke-direct {v5, v2, v6}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    const-string v6, "release_id"

    invoke-virtual {v4, v6}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v5}, Ljava/io/File;->isFile()Z

    move-result v7

    if-eqz v7, :cond_61

    new-instance v7, Ljava/lang/String;

    new-instance v8, Ljava/io/FileInputStream;

    invoke-direct {v8, v5}, Ljava/io/FileInputStream;-><init>(Ljava/io/File;)V

    invoke-static {v8}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->readAll(Ljava/io/InputStream;)[B

    move-result-object v8

    sget-object v9, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-direct {v7, v8, v9}, Ljava/lang/String;-><init>([BLjava/nio/charset/Charset;)V

    goto :goto_63

    :cond_61
    const-string v7, ""

    :goto_63
    invoke-virtual {v6, v7}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v8

    if-nez v8, :cond_f9

    const-string v8, "files"

    invoke-virtual {v4, v8}, Lorg/json/JSONObject;->getJSONArray(Ljava/lang/String;)Lorg/json/JSONArray;

    move-result-object v8

    new-instance v9, Ljava/lang/StringBuilder;

    invoke-direct {v9}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v2}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v10

    invoke-virtual {v9, v10}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v9

    sget-object v10, Ljava/io/File;->separator:Ljava/lang/String;

    invoke-virtual {v9, v10}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v9

    invoke-virtual {v9}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v9

    const/4 v10, 0x0

    :goto_87
    invoke-virtual {v8}, Lorg/json/JSONArray;->length()I

    move-result v11

    if-ge v10, v11, :cond_d6

    invoke-virtual {v8, v10}, Lorg/json/JSONArray;->getJSONObject(I)Lorg/json/JSONObject;

    move-result-object v11

    const-string v12, "path"

    invoke-virtual {v11, v12}, Lorg/json/JSONObject;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v11

    new-instance v12, Ljava/io/File;

    invoke-direct {v12, v2, v11}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    invoke-virtual {v12}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v13

    invoke-virtual {v13, v9}, Ljava/lang/String;->startsWith(Ljava/lang/String;)Z

    move-result v13

    if-eqz v13, :cond_ce

    const-string v13, "outputs/efootball/local-club.sqlite3"

    invoke-virtual {v11, v13}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v13

    if-eqz v13, :cond_b5

    invoke-virtual {v12}, Ljava/io/File;->exists()Z

    move-result v13

    if-eqz v13, :cond_b5

    goto :goto_cb

    :cond_b5
    new-instance v13, Ljava/lang/StringBuilder;

    invoke-direct {v13}, Ljava/lang/StringBuilder;-><init>()V

    const-string v14, "gateway-release/"

    invoke-virtual {v13, v14}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v13

    invoke-virtual {v13, v11}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v13

    invoke-virtual {v13}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v13

    invoke-static {v1, v13, v12}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->copyAsset(Landroid/content/Context;Ljava/lang/String;Ljava/io/File;)V

    :goto_cb
    add-int/lit8 v10, v10, 0x1

    goto :goto_87

    :cond_ce
    new-instance v13, Ljava/io/IOException;

    const-string v14, "asset path escapes root"

    invoke-direct {v13, v14}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v13

    :cond_d6
    new-instance v10, Ljava/io/FileOutputStream;

    invoke-direct {v10, v5}, Ljava/io/FileOutputStream;-><init>(Ljava/io/File;)V
    :try_end_db
    .catchall {:try_start_9 .. :try_end_db} :catchall_151

    :try_start_db
    sget-object v11, Ljava/nio/charset/StandardCharsets;->UTF_8:Ljava/nio/charset/Charset;

    invoke-virtual {v6, v11}, Ljava/lang/String;->getBytes(Ljava/nio/charset/Charset;)[B

    move-result-object v11

    invoke-virtual {v10, v11}, Ljava/io/FileOutputStream;->write([B)V

    invoke-virtual {v10}, Ljava/io/FileOutputStream;->getFD()Ljava/io/FileDescriptor;

    move-result-object v11

    invoke-virtual {v11}, Ljava/io/FileDescriptor;->sync()V
    :try_end_eb
    .catchall {:try_start_db .. :try_end_eb} :catchall_ef

    :try_start_eb
    invoke-virtual {v10}, Ljava/io/FileOutputStream;->close()V
    :try_end_ee
    .catchall {:try_start_eb .. :try_end_ee} :catchall_151

    goto :goto_f9

    :catchall_ef
    move-exception v11

    :try_start_f0
    invoke-virtual {v10}, Ljava/io/FileOutputStream;->close()V
    :try_end_f3
    .catchall {:try_start_f0 .. :try_end_f3} :catchall_f4

    goto :goto_f8

    :catchall_f4
    move-exception v12

    :try_start_f5
    invoke-virtual {v11, v12}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :goto_f8
    throw v11

    :cond_f9
    :goto_f9
    invoke-static {v1}, Lorg/efootballrevival/bootstrap/GatewayGuard;->prepareCorpus(Landroid/content/Context;)V

    invoke-static {}, Lcom/chaquo/python/Python;->isStarted()Z

    move-result v8

    if-nez v8, :cond_10a

    new-instance v8, Lcom/chaquo/python/android/AndroidPlatform;

    invoke-direct {v8, v1}, Lcom/chaquo/python/android/AndroidPlatform;-><init>(Landroid/content/Context;)V

    invoke-static {v8}, Lcom/chaquo/python/Python;->start(Lcom/chaquo/python/Python$Platform;)V

    :cond_10a
    new-instance v8, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;

    invoke-direct {v8, v2}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;-><init>(Ljava/io/File;)V
    :try_end_10f
    .catchall {:try_start_f5 .. :try_end_10f} :catchall_151

    :try_start_10f
    iget-object v9, v8, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    new-instance v10, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda2;

    invoke-direct {v10, v2}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda2;-><init>(Ljava/io/File;)V

    invoke-interface {v9, v10}, Ljava/util/concurrent/ExecutorService;->submit(Ljava/util/concurrent/Callable;)Ljava/util/concurrent/Future;

    move-result-object v9

    sget-object v10, Ljava/util/concurrent/TimeUnit;->SECONDS:Ljava/util/concurrent/TimeUnit;

    const-wide/16 v11, 0x78

    invoke-interface {v9, v11, v12, v10}, Ljava/util/concurrent/Future;->get(JLjava/util/concurrent/TimeUnit;)Ljava/lang/Object;

    move-result-object v9

    check-cast v9, Ljava/lang/String;

    const/16 v10, 0x7530

    const/4 v11, 0x1

    invoke-virtual {v8, v10, v11}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->start(IZ)V

    sput-object v8, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->instance:Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;

    const-string v10, "EFOOTBALL_GATEWAY"

    new-instance v11, Ljava/lang/StringBuilder;

    invoke-direct {v11}, Ljava/lang/StringBuilder;-><init>()V

    const-string v12, "ready "

    invoke-virtual {v11, v12}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v11

    invoke-virtual {v11, v9}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v11

    invoke-virtual {v11}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v11

    invoke-static {v10, v11}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I
    :try_end_144
    .catch Ljava/lang/Exception; {:try_start_10f .. :try_end_144} :catch_147
    .catchall {:try_start_10f .. :try_end_144} :catchall_151

    nop

    monitor-exit v0

    return-void

    :catch_147
    move-exception v9

    :try_start_148
    invoke-virtual {v8}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->stop()V

    iget-object v10, v8, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    invoke-interface {v10}, Ljava/util/concurrent/ExecutorService;->shutdownNow()Ljava/util/List;

    throw v9

    :catchall_151
    move-exception p0

    monitor-exit v0
    :try_end_153
    .catchall {:try_start_148 .. :try_end_153} :catchall_151

    throw p0
.end method

.method public static exercise(Landroid/content/Context;)Ljava/lang/String;
    .registers 9
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    invoke-static {p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->ensureStarted(Landroid/content/Context;)V

    sget-object v0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->instance:Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;

    iget-object v0, v0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    new-instance v1, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda3;

    invoke-direct {v1}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda3;-><init>()V

    invoke-interface {v0, v1}, Ljava/util/concurrent/ExecutorService;->submit(Ljava/util/concurrent/Callable;)Ljava/util/concurrent/Future;

    move-result-object v0

    sget-object v1, Ljava/util/concurrent/TimeUnit;->SECONDS:Ljava/util/concurrent/TimeUnit;

    const-wide/16 v2, 0xa

    invoke-interface {v0, v2, v3, v1}, Ljava/util/concurrent/Future;->get(JLjava/util/concurrent/TimeUnit;)Ljava/lang/Object;

    move-result-object v0

    check-cast v0, [B

    new-instance v1, Ljava/net/URL;

    const-string v4, "https://pes22-game.cs.konami.net/gate/CMD_LOGIN.php"

    invoke-direct {v1, v4}, Ljava/net/URL;-><init>(Ljava/lang/String;)V

    invoke-static {v1}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->open(Ljava/net/URL;)Ljava/net/URLConnection;

    move-result-object v1

    check-cast v1, Ljava/net/HttpURLConnection;

    const/16 v4, 0x1388

    invoke-virtual {v1, v4}, Ljava/net/HttpURLConnection;->setConnectTimeout(I)V

    const v4, 0x15f90

    invoke-virtual {v1, v4}, Ljava/net/HttpURLConnection;->setReadTimeout(I)V

    const-string v4, "POST"

    invoke-virtual {v1, v4}, Ljava/net/HttpURLConnection;->setRequestMethod(Ljava/lang/String;)V

    const/4 v4, 0x1

    invoke-virtual {v1, v4}, Ljava/net/HttpURLConnection;->setDoOutput(Z)V

    array-length v5, v0

    invoke-virtual {v1, v5}, Ljava/net/HttpURLConnection;->setFixedLengthStreamingMode(I)V

    const-string v5, "Content-Encoding"

    const-string v6, "gzip"

    invoke-virtual {v1, v5, v6}, Ljava/net/HttpURLConnection;->setRequestProperty(Ljava/lang/String;Ljava/lang/String;)V

    const-string v7, "Accept-Encoding"

    invoke-virtual {v1, v7, v6}, Ljava/net/HttpURLConnection;->setRequestProperty(Ljava/lang/String;Ljava/lang/String;)V

    invoke-virtual {v1}, Ljava/net/HttpURLConnection;->getOutputStream()Ljava/io/OutputStream;

    move-result-object v6

    :try_start_4f
    invoke-virtual {v6, v0}, Ljava/io/OutputStream;->write([B)V
    :try_end_52
    .catchall {:try_start_4f .. :try_end_52} :catchall_af

    if-eqz v6, :cond_57

    invoke-virtual {v6}, Ljava/io/OutputStream;->close()V

    :cond_57
    :try_start_57
    invoke-virtual {v1}, Ljava/net/HttpURLConnection;->getResponseCode()I

    move-result v6

    const/16 v7, 0xc8

    if-ne v6, v7, :cond_a2

    const-string v6, "0"

    const-string v7, "Response-Kind"

    invoke-virtual {v1, v7}, Ljava/net/HttpURLConnection;->getHeaderField(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v7

    invoke-virtual {v6, v7}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v6

    if-eqz v6, :cond_a2

    invoke-virtual {v1, v5}, Ljava/net/HttpURLConnection;->getHeaderField(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v5

    if-nez v5, :cond_9a

    invoke-virtual {v1}, Ljava/net/HttpURLConnection;->getContentLength()I

    move-result v5

    if-lt v5, v4, :cond_9a

    invoke-virtual {v1}, Ljava/net/HttpURLConnection;->getInputStream()Ljava/io/InputStream;

    move-result-object v4

    invoke-static {v4}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->readAll(Ljava/io/InputStream;)[B

    move-result-object v4

    sget-object v5, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->instance:Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;

    iget-object v5, v5, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    new-instance v6, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda4;

    invoke-direct {v6, v4}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda4;-><init>([B)V

    invoke-interface {v5, v6}, Ljava/util/concurrent/ExecutorService;->submit(Ljava/util/concurrent/Callable;)Ljava/util/concurrent/Future;

    move-result-object v5

    sget-object v6, Ljava/util/concurrent/TimeUnit;->SECONDS:Ljava/util/concurrent/TimeUnit;

    invoke-interface {v5, v2, v3, v6}, Ljava/util/concurrent/Future;->get(JLjava/util/concurrent/TimeUnit;)Ljava/lang/Object;

    move-result-object v2

    check-cast v2, Ljava/lang/String;
    :try_end_96
    .catchall {:try_start_57 .. :try_end_96} :catchall_aa

    invoke-virtual {v1}, Ljava/net/HttpURLConnection;->disconnect()V

    return-object v2

    :cond_9a
    :try_start_9a
    new-instance v2, Ljava/io/IOException;

    const-string v3, "encrypted response was recompressed or lost its fixed length"

    invoke-direct {v2, v3}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v2

    :cond_a2
    new-instance v2, Ljava/io/IOException;

    const-string v3, "wire HTTP response failed"

    invoke-direct {v2, v3}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v2
    :try_end_aa
    .catchall {:try_start_9a .. :try_end_aa} :catchall_aa

    :catchall_aa
    move-exception v2

    invoke-virtual {v1}, Ljava/net/HttpURLConnection;->disconnect()V

    throw v2

    :catchall_af
    move-exception v2

    if-eqz v6, :cond_ba

    :try_start_b2
    invoke-virtual {v6}, Ljava/io/OutputStream;->close()V
    :try_end_b5
    .catchall {:try_start_b2 .. :try_end_b5} :catchall_b6

    goto :goto_ba

    :catchall_b6
    move-exception v3

    invoke-virtual {v2, v3}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :cond_ba
    :goto_ba
    throw v2
.end method

.method static synthetic lambda$ensureStarted$0(Ljava/io/File;)Ljava/lang/String;
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    invoke-static {}, Lcom/chaquo/python/Python;->getInstance()Lcom/chaquo/python/Python;

    move-result-object v0

    const-string v1, "embedded_gateway"

    invoke-virtual {v0, v1}, Lcom/chaquo/python/Python;->getModule(Ljava/lang/String;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    invoke-virtual {p0}, Ljava/io/File;->getAbsolutePath()Ljava/lang/String;

    move-result-object v1

    filled-new-array {v1}, [Ljava/lang/Object;

    move-result-object v1

    const-string v2, "initialize"

    invoke-virtual {v0, v2, v1}, Lcom/chaquo/python/PyObject;->callAttr(Ljava/lang/String;[Ljava/lang/Object;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    invoke-virtual {v0}, Lcom/chaquo/python/PyObject;->toString()Ljava/lang/String;

    move-result-object v0

    return-object v0
.end method

.method static synthetic lambda$exercise$3()[B
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    invoke-static {}, Lcom/chaquo/python/Python;->getInstance()Lcom/chaquo/python/Python;

    move-result-object v0

    const-string v1, "embedded_gateway"

    invoke-virtual {v0, v1}, Lcom/chaquo/python/Python;->getModule(Ljava/lang/String;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    const/4 v1, 0x0

    new-array v1, v1, [Ljava/lang/Object;

    const-string v2, "make_login_request"

    invoke-virtual {v0, v2, v1}, Lcom/chaquo/python/PyObject;->callAttr(Ljava/lang/String;[Ljava/lang/Object;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    const-class v1, [B

    invoke-virtual {v0, v1}, Lcom/chaquo/python/PyObject;->toJava(Ljava/lang/Class;)Ljava/lang/Object;

    move-result-object v0

    check-cast v0, [B

    return-object v0
.end method

.method static synthetic lambda$exercise$4([B)Ljava/lang/String;
    .registers 4
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    invoke-static {}, Lcom/chaquo/python/Python;->getInstance()Lcom/chaquo/python/Python;

    move-result-object v0

    const-string v1, "embedded_gateway"

    invoke-virtual {v0, v1}, Lcom/chaquo/python/Python;->getModule(Ljava/lang/String;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    filled-new-array {p0}, [Ljava/lang/Object;

    move-result-object v1

    const-string v2, "verify_login"

    invoke-virtual {v0, v2, v1}, Lcom/chaquo/python/PyObject;->callAttr(Ljava/lang/String;[Ljava/lang/Object;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    invoke-virtual {v0}, Lcom/chaquo/python/PyObject;->toString()Ljava/lang/String;

    move-result-object v0

    return-object v0
.end method

.method static synthetic lambda$serve$1()Ljava/lang/String;
    .registers 3
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    invoke-static {}, Lcom/chaquo/python/Python;->getInstance()Lcom/chaquo/python/Python;

    move-result-object v0

    const-string v1, "embedded_gateway"

    invoke-virtual {v0, v1}, Lcom/chaquo/python/Python;->getModule(Ljava/lang/String;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    const/4 v1, 0x0

    new-array v1, v1, [Ljava/lang/Object;

    const-string v2, "status"

    invoke-virtual {v0, v2, v1}, Lcom/chaquo/python/PyObject;->callAttr(Ljava/lang/String;[Ljava/lang/Object;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    invoke-virtual {v0}, Lcom/chaquo/python/PyObject;->toString()Ljava/lang/String;

    move-result-object v0

    return-object v0
.end method

.method static synthetic lambda$serve$2(Ljava/lang/String;[B)[B
    .registers 5
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/lang/Exception;
        }
    .end annotation

    invoke-static {}, Lcom/chaquo/python/Python;->getInstance()Lcom/chaquo/python/Python;

    move-result-object v0

    const-string v1, "embedded_gateway"

    invoke-virtual {v0, v1}, Lcom/chaquo/python/Python;->getModule(Ljava/lang/String;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    filled-new-array {p0, p1}, [Ljava/lang/Object;

    move-result-object v1

    const-string v2, "handle"

    invoke-virtual {v0, v2, v1}, Lcom/chaquo/python/PyObject;->callAttr(Ljava/lang/String;[Ljava/lang/Object;)Lcom/chaquo/python/PyObject;

    move-result-object v0

    const-class v1, [B

    invoke-virtual {v0, v1}, Lcom/chaquo/python/PyObject;->toJava(Ljava/lang/Class;)Ljava/lang/Object;

    move-result-object v0

    check-cast v0, [B

    return-object v0
.end method

.method public static open(Ljava/net/URL;)Ljava/net/URLConnection;
    .registers 10
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    invoke-virtual {p0}, Ljava/net/URL;->getHost()Ljava/lang/String;

    move-result-object v0

    const-string v1, "pes22-game.cs.konami.net"

    invoke-virtual {v0, v1}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v1

    const/4 v2, 0x1

    if-nez v1, :cond_1c

    invoke-virtual {p0}, Ljava/net/URL;->getPath()Ljava/lang/String;

    move-result-object v1

    const-string v3, "/CMD_"

    invoke-virtual {v1, v3}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v1

    if-eqz v1, :cond_1a

    goto :goto_1c

    :cond_1a
    const/4 v1, 0x0

    goto :goto_1d

    :cond_1c
    :goto_1c
    move v1, v2

    :goto_1d
    invoke-virtual {p0}, Ljava/net/URL;->getPath()Ljava/lang/String;

    move-result-object v3

    const-string v4, "/livedata/"

    invoke-virtual {v3, v4}, Ljava/lang/String;->contains(Ljava/lang/CharSequence;)Z

    move-result v3

    if-nez v1, :cond_30

    if-nez v3, :cond_30

    invoke-virtual {p0}, Ljava/net/URL;->openConnection()Ljava/net/URLConnection;

    move-result-object v2

    return-object v2

    :cond_30
    sget-object v5, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->instance:Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;

    if-eqz v5, :cond_ae

    invoke-virtual {p0}, Ljava/net/URL;->getFile()Ljava/lang/String;

    move-result-object v5

    if-eqz v3, :cond_7e

    new-instance v6, Ljava/lang/StringBuilder;

    invoke-direct {v6}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v6, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v4

    invoke-virtual {p0}, Ljava/net/URL;->getPath()Ljava/lang/String;

    move-result-object v6

    invoke-virtual {p0}, Ljava/net/URL;->getPath()Ljava/lang/String;

    move-result-object v7

    const/16 v8, 0x2f

    invoke-virtual {v7, v8}, Ljava/lang/String;->lastIndexOf(I)I

    move-result v7

    add-int/2addr v7, v2

    invoke-virtual {v6, v7}, Ljava/lang/String;->substring(I)Ljava/lang/String;

    move-result-object v2

    invoke-virtual {v4, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v2

    invoke-virtual {v2}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v5

    const-string v8, "/livedata/efootxi-cup-(?:ucl-list|ucl-announce|world-cup-list|world-cup-announce|euro-list|euro-announce)\\.jpg"

    invoke-virtual {v5, v8}, Ljava/lang/String;->matches(Ljava/lang/String;)Z

    move-result v8

    if-eqz v8, :cond_7e

    invoke-virtual {p0}, Ljava/net/URL;->getQuery()Ljava/lang/String;

    move-result-object v8

    if-eqz v8, :cond_7e

    const-string v6, "rev=[0-9a-f]{16}"

    invoke-virtual {v8, v6}, Ljava/lang/String;->matches(Ljava/lang/String;)Z

    move-result v6

    if-eqz v6, :cond_7e

    const-string v6, "?"

    invoke-virtual {v5, v6}, Ljava/lang/String;->concat(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v5

    invoke-virtual {v5, v8}, Ljava/lang/String;->concat(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v5

    :cond_7e
    new-instance v2, Ljava/net/URL;

    const-string v4, "127.0.0.1"

    invoke-static {}, Lorg/efootballrevival/bootstrap/GatewayGuard;->port()I

    move-result v6

    const-string v7, "http"

    invoke-direct {v2, v7, v4, v6, v5}, Ljava/net/URL;-><init>(Ljava/lang/String;Ljava/lang/String;ILjava/lang/String;)V

    new-instance v4, Ljava/lang/StringBuilder;

    invoke-direct {v4}, Ljava/lang/StringBuilder;-><init>()V

    const-string v6, "route "

    invoke-virtual {v4, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v4

    invoke-virtual {p0}, Ljava/net/URL;->getPath()Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v4, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v4

    invoke-virtual {v4}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v4

    const-string v6, "EFOOTBALL_GATEWAY"

    invoke-static {v6, v4}, Landroid/util/Log;->i(Ljava/lang/String;Ljava/lang/String;)I

    sget-object v4, Ljava/net/Proxy;->NO_PROXY:Ljava/net/Proxy;

    invoke-virtual {v2, v4}, Ljava/net/URL;->openConnection(Ljava/net/Proxy;)Ljava/net/URLConnection;

    move-result-object v4

    return-object v4

    :cond_ae
    new-instance v2, Ljava/io/IOException;

    const-string v4, "embedded gateway not ready"

    invoke-direct {v2, v4}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v2
.end method

.method private static readAll(Ljava/io/InputStream;)[B
    .registers 7
    .annotation system Ldalvik/annotation/Throws;
        value = {
            Ljava/io/IOException;
        }
    .end annotation

    move-object v0, p0

    :try_start_1
    new-instance v1, Ljava/io/ByteArrayOutputStream;

    invoke-direct {v1}, Ljava/io/ByteArrayOutputStream;-><init>()V
    :try_end_6
    .catchall {:try_start_1 .. :try_end_6} :catchall_2e

    const/high16 v2, 0x10000

    :try_start_8
    new-array v2, v2, [B

    :goto_a
    invoke-virtual {v0, v2}, Ljava/io/InputStream;->read([B)I

    move-result v3

    move v4, v3

    const/4 v5, -0x1

    if-eq v3, v5, :cond_17

    const/4 v3, 0x0

    invoke-virtual {v1, v2, v3, v4}, Ljava/io/ByteArrayOutputStream;->write([BII)V

    goto :goto_a

    :cond_17
    invoke-virtual {v1}, Ljava/io/ByteArrayOutputStream;->toByteArray()[B

    move-result-object v3
    :try_end_1b
    .catchall {:try_start_8 .. :try_end_1b} :catchall_24

    :try_start_1b
    invoke-virtual {v1}, Ljava/io/ByteArrayOutputStream;->close()V
    :try_end_1e
    .catchall {:try_start_1b .. :try_end_1e} :catchall_2e

    if-eqz v0, :cond_23

    invoke-virtual {v0}, Ljava/io/InputStream;->close()V

    :cond_23
    return-object v3

    :catchall_24
    move-exception v2

    :try_start_25
    invoke-virtual {v1}, Ljava/io/ByteArrayOutputStream;->close()V
    :try_end_28
    .catchall {:try_start_25 .. :try_end_28} :catchall_29

    goto :goto_2d

    :catchall_29
    move-exception v3

    :try_start_2a
    invoke-virtual {v2, v3}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :goto_2d
    throw v2
    :try_end_2e
    .catchall {:try_start_2a .. :try_end_2e} :catchall_2e

    :catchall_2e
    move-exception v1

    if-eqz v0, :cond_39

    :try_start_31
    invoke-virtual {v0}, Ljava/io/InputStream;->close()V
    :try_end_34
    .catchall {:try_start_31 .. :try_end_34} :catchall_35

    goto :goto_39

    :catchall_35
    move-exception v2

    invoke-virtual {v1, v2}, Ljava/lang/Throwable;->addSuppressed(Ljava/lang/Throwable;)V

    :cond_39
    :goto_39
    throw v1
.end method


# virtual methods
.method public serve(Lfi/iki/elonen/NanoHTTPD$IHTTPSession;)Lfi/iki/elonen/NanoHTTPD$Response;
    .registers 12

    const-string v0, "/livedata/"

    const-string v1, "text/plain"

    invoke-interface {p1}, Lfi/iki/elonen/NanoHTTPD$IHTTPSession;->getUri()Ljava/lang/String;

    move-result-object v2

    :try_start_8
    invoke-interface {p1}, Lfi/iki/elonen/NanoHTTPD$IHTTPSession;->getMethod()Lfi/iki/elonen/NanoHTTPD$Method;

    move-result-object v3

    sget-object v4, Lfi/iki/elonen/NanoHTTPD$Method;->GET:Lfi/iki/elonen/NanoHTTPD$Method;

    if-ne v3, v4, :cond_36

    const-string v3, "/health"

    invoke-virtual {v2, v3}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v3

    if-eqz v3, :cond_36

    iget-object v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    new-instance v3, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda0;

    invoke-direct {v3}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda0;-><init>()V

    invoke-interface {v0, v3}, Ljava/util/concurrent/ExecutorService;->submit(Ljava/util/concurrent/Callable;)Ljava/util/concurrent/Future;

    move-result-object v0

    sget-object v3, Ljava/util/concurrent/TimeUnit;->SECONDS:Ljava/util/concurrent/TimeUnit;

    const-wide/16 v4, 0xa

    invoke-interface {v0, v4, v5, v3}, Ljava/util/concurrent/Future;->get(JLjava/util/concurrent/TimeUnit;)Ljava/lang/Object;

    move-result-object v0

    check-cast v0, Ljava/lang/String;

    sget-object v3, Lfi/iki/elonen/NanoHTTPD$Response$Status;->OK:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v4, "application/json"

    invoke-static {v3, v4, v0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/lang/String;)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v1

    return-object v1

    :cond_36
    invoke-interface {p1}, Lfi/iki/elonen/NanoHTTPD$IHTTPSession;->getMethod()Lfi/iki/elonen/NanoHTTPD$Method;

    move-result-object v3

    sget-object v4, Lfi/iki/elonen/NanoHTTPD$Method;->GET:Lfi/iki/elonen/NanoHTTPD$Method;

    if-ne v3, v4, :cond_e3

    const-string v9, "/prd/livedata/efootxi-cup-(?:ucl-list|ucl-announce|world-cup-list|world-cup-announce|euro-list|euro-announce)\\.jpg"

    invoke-virtual {v2, v9}, Ljava/lang/String;->matches(Ljava/lang/String;)Z

    move-result v9

    if-eqz v9, :cond_4b

    const/4 v9, 0x4

    invoke-virtual {v2, v9}, Ljava/lang/String;->substring(I)Ljava/lang/String;

    move-result-object v2

    :cond_4b
    invoke-virtual {v2, v0}, Ljava/lang/String;->startsWith(Ljava/lang/String;)Z

    move-result v3

    if-eqz v3, :cond_e3

    new-instance v3, Ljava/io/File;

    iget-object v4, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->payload:Ljava/io/File;

    const-string v5, "livedata"

    invoke-direct {v3, v4, v5}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    new-instance v4, Ljava/io/File;

    invoke-virtual {v0}, Ljava/lang/String;->length()I

    move-result v0

    invoke-virtual {v2, v0}, Ljava/lang/String;->substring(I)Ljava/lang/String;

    move-result-object v0

    invoke-direct {v4, v3, v0}, Ljava/io/File;-><init>(Ljava/io/File;Ljava/lang/String;)V

    move-object v0, v4

    invoke-virtual {v0}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v4

    new-instance v5, Ljava/lang/StringBuilder;

    invoke-direct {v5}, Ljava/lang/StringBuilder;-><init>()V

    invoke-virtual {v3}, Ljava/io/File;->getCanonicalPath()Ljava/lang/String;

    move-result-object v6

    invoke-virtual {v5, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v5

    sget-object v6, Ljava/io/File;->separator:Ljava/lang/String;

    invoke-virtual {v5, v6}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v5

    invoke-virtual {v5}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v5

    invoke-virtual {v4, v5}, Ljava/lang/String;->startsWith(Ljava/lang/String;)Z

    move-result v4

    if-eqz v4, :cond_da

    invoke-static {v0}, Lorg/efootballrevival/bootstrap/HotUpdateFiles;->serveLiveData(Ljava/io/File;)Ljava/io/File;

    move-result-object v0

    invoke-virtual {v0}, Ljava/io/File;->isFile()Z

    move-result v4

    if-nez v4, :cond_94

    goto :goto_da

    :cond_94
    sget-object v4, Lfi/iki/elonen/NanoHTTPD$Response$Status;->OK:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v5, "application/octet-stream"

    const-string v9, "/livedata/efootxi-home-(players|coaches|editor|indicators|diy|skills|trending|boosters|search|plans|stadium|shop|kits|patches|fps)\\.jpg"

    invoke-virtual {v2, v9}, Ljava/lang/String;->matches(Ljava/lang/String;)Z

    move-result v9

    if-eqz v9, :cond_a2

    const-string v5, "image/jpeg"

    :cond_a2
    const-string v9, "/livedata/efootxi-cup-(?:ucl-list|ucl-announce|world-cup-list|world-cup-announce|euro-list|euro-announce)\\.jpg"

    invoke-virtual {v2, v9}, Ljava/lang/String;->matches(Ljava/lang/String;)Z

    move-result v9

    if-eqz v9, :cond_ac

    const-string v5, "image/jpeg"

    :cond_ac
    const-string v9, "/livedata/efootxi-legal-(?:pes|myclub|privacy|pes-japan|myclub-japan|fund-law-japan|commercial-law-japan)-(?:en|en-us|zh-cn|zh-tw|ja|ko|fr|de|it|es|es-mx|pt|pt-br|ru|tr|id|th|ar)\\.html"

    invoke-virtual {v2, v9}, Ljava/lang/String;->matches(Ljava/lang/String;)Z

    move-result v9

    if-eqz v9, :cond_b6

    const-string v5, "text/html; charset=utf-8"

    :cond_b6
    new-instance v6, Ljava/io/FileInputStream;

    invoke-direct {v6, v0}, Ljava/io/FileInputStream;-><init>(Ljava/io/File;)V

    invoke-virtual {v0}, Ljava/io/File;->length()J

    move-result-wide v7

    invoke-static {v4, v5, v6, v7, v8}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/io/InputStream;J)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v6

    const-string v9, "image/jpeg"

    invoke-virtual {v5, v9}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v9

    if-eqz v9, :cond_d9

    const-string v4, "Cache-Control"

    const-string v5, "private, max-age=31536000, immutable"

    invoke-virtual {v6, v4, v5}, Lfi/iki/elonen/NanoHTTPD$Response;->addHeader(Ljava/lang/String;Ljava/lang/String;)V

    const-string v4, "X-Content-Type-Options"

    const-string v5, "nosniff"

    invoke-virtual {v6, v4, v5}, Lfi/iki/elonen/NanoHTTPD$Response;->addHeader(Ljava/lang/String;Ljava/lang/String;)V

    :cond_d9
    return-object v6

    :cond_da
    :goto_da
    sget-object v4, Lfi/iki/elonen/NanoHTTPD$Response$Status;->NOT_FOUND:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v5, "resource missing"

    invoke-static {v4, v1, v5}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/lang/String;)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v1

    return-object v1

    :cond_e3
    invoke-interface {p1}, Lfi/iki/elonen/NanoHTTPD$IHTTPSession;->getMethod()Lfi/iki/elonen/NanoHTTPD$Method;

    move-result-object v0

    sget-object v3, Lfi/iki/elonen/NanoHTTPD$Method;->POST:Lfi/iki/elonen/NanoHTTPD$Method;

    if-eq v0, v3, :cond_f4

    sget-object v0, Lfi/iki/elonen/NanoHTTPD$Response$Status;->METHOD_NOT_ALLOWED:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v3, "POST required"

    invoke-static {v0, v1, v3}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/lang/String;)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v0

    return-object v0

    :cond_f4
    invoke-interface {p1}, Lfi/iki/elonen/NanoHTTPD$IHTTPSession;->getHeaders()Ljava/util/Map;

    move-result-object v0

    const-string v3, "content-length"

    const-string v4, "-1"

    invoke-interface {v0, v3, v4}, Ljava/util/Map;->getOrDefault(Ljava/lang/Object;Ljava/lang/Object;)Ljava/lang/Object;

    move-result-object v0

    check-cast v0, Ljava/lang/String;

    invoke-static {v0}, Ljava/lang/Integer;->parseInt(Ljava/lang/String;)I

    move-result v0

    if-ltz v0, :cond_15b

    const/high16 v3, 0x800000

    if-le v0, v3, :cond_10d

    goto :goto_15b

    :cond_10d
    new-array v3, v0, [B

    const/4 v4, 0x0

    :goto_110
    if-ge v4, v0, :cond_128

    invoke-interface {p1}, Lfi/iki/elonen/NanoHTTPD$IHTTPSession;->getInputStream()Ljava/io/InputStream;

    move-result-object v5

    sub-int v6, v0, v4

    invoke-virtual {v5, v3, v4, v6}, Ljava/io/InputStream;->read([BII)I

    move-result v5

    if-ltz v5, :cond_120

    add-int/2addr v4, v5

    goto :goto_110

    :cond_120
    new-instance v6, Ljava/io/IOException;

    const-string v7, "truncated encrypted body"

    invoke-direct {v6, v7}, Ljava/io/IOException;-><init>(Ljava/lang/String;)V

    throw v6

    :cond_128
    iget-object v4, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->business:Ljava/util/concurrent/ExecutorService;

    new-instance v5, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;

    invoke-direct {v5, v2, v3}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway$$ExternalSyntheticLambda1;-><init>(Ljava/lang/String;[B)V

    invoke-interface {v4, v5}, Ljava/util/concurrent/ExecutorService;->submit(Ljava/util/concurrent/Callable;)Ljava/util/concurrent/Future;

    move-result-object v4

    sget-object v5, Ljava/util/concurrent/TimeUnit;->SECONDS:Ljava/util/concurrent/TimeUnit;

    const-wide/16 v6, 0x5a

    invoke-interface {v4, v6, v7, v5}, Ljava/util/concurrent/Future;->get(JLjava/util/concurrent/TimeUnit;)Ljava/lang/Object;

    move-result-object v4

    check-cast v4, [B

    sget-object v5, Lfi/iki/elonen/NanoHTTPD$Response$Status;->OK:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v6, "application/json;charset=UTF-8"

    new-instance v7, Ljava/io/ByteArrayInputStream;

    invoke-direct {v7, v4}, Ljava/io/ByteArrayInputStream;-><init>([B)V

    array-length v8, v4

    int-to-long v8, v8

    invoke-static {v5, v6, v7, v8, v9}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/io/InputStream;J)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v5

    const-string v6, "Response-Kind"

    const-string v7, "0"

    invoke-virtual {v5, v6, v7}, Lfi/iki/elonen/NanoHTTPD$Response;->addHeader(Ljava/lang/String;Ljava/lang/String;)V

    const-string v6, "Connection"

    const-string v7, "close"

    invoke-virtual {v5, v6, v7}, Lfi/iki/elonen/NanoHTTPD$Response;->addHeader(Ljava/lang/String;Ljava/lang/String;)V

    return-object v5

    :cond_15b
    :goto_15b
    sget-object v3, Lfi/iki/elonen/NanoHTTPD$Response$Status;->BAD_REQUEST:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v4, "invalid body length"

    invoke-static {v3, v1, v4}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/lang/String;)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v1
    :try_end_163
    .catch Ljava/lang/Exception; {:try_start_8 .. :try_end_163} :catch_164

    return-object v1

    :catch_164
    move-exception v0

    new-instance v3, Ljava/lang/StringBuilder;

    invoke-direct {v3}, Ljava/lang/StringBuilder;-><init>()V

    const-string v4, "request failed "

    invoke-virtual {v3, v4}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v3

    invoke-virtual {v3, v2}, Ljava/lang/StringBuilder;->append(Ljava/lang/String;)Ljava/lang/StringBuilder;

    move-result-object v3

    invoke-virtual {v3}, Ljava/lang/StringBuilder;->toString()Ljava/lang/String;

    move-result-object v3

    const-string v4, "EFOOTBALL_GATEWAY"

    invoke-static {v4, v3, v0}, Landroid/util/Log;->e(Ljava/lang/String;Ljava/lang/String;Ljava/lang/Throwable;)I

    sget-object v3, Lfi/iki/elonen/NanoHTTPD$Response$Status;->INTERNAL_ERROR:Lfi/iki/elonen/NanoHTTPD$Response$Status;

    const-string v4, "local gateway request failed"

    invoke-static {v3, v1, v4}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->newFixedLengthResponse(Lfi/iki/elonen/NanoHTTPD$Response$IStatus;Ljava/lang/String;Ljava/lang/String;)Lfi/iki/elonen/NanoHTTPD$Response;

    move-result-object v1

    return-object v1
.end method

.method protected useGzipWhenAccepted(Lfi/iki/elonen/NanoHTTPD$Response;)Z
    .registers 3

    const/4 v0, 0x0

    return v0
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation.smali
--- BEGIN SMALI ---
.class public final Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;
.super Landroid/app/Instrumentation;
.source "EmbeddedGatewayInstrumentation.java"


# instance fields
.field private checkDocuments:Z


# direct methods
.method public constructor <init>()V
    .registers 1

    invoke-direct {p0}, Landroid/app/Instrumentation;-><init>()V

    return-void
.end method


# virtual methods
.method public onCreate(Landroid/os/Bundle;)V
    .registers 4

    invoke-super {p0, p1}, Landroid/app/Instrumentation;->onCreate(Landroid/os/Bundle;)V

    if-eqz p1, :cond_15

    const-string v0, "documents"

    invoke-virtual {p1, v0}, Landroid/os/Bundle;->getString(Ljava/lang/String;)Ljava/lang/String;

    move-result-object v0

    const-string v1, "true"

    invoke-virtual {v1, v0}, Ljava/lang/String;->equals(Ljava/lang/Object;)Z

    move-result v0

    if-eqz v0, :cond_15

    const/4 v0, 0x1

    goto :goto_16

    :cond_15
    const/4 v0, 0x0

    :goto_16
    iput-boolean v0, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->checkDocuments:Z

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->start()V

    return-void
.end method

.method public onStart()V
    .registers 5

    const-string v0, "result"

    new-instance v1, Landroid/os/Bundle;

    invoke-direct {v1}, Landroid/os/Bundle;-><init>()V

    :try_start_7
    iget-boolean v2, p0, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->checkDocuments:Z

    if-eqz v2, :cond_18

    const-string v2, "documents"

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->getTargetContext()Landroid/content/Context;

    move-result-object v3

    invoke-static {v3}, Lorg/efootballrevival/runtimeprobe/DocumentProviderChecks;->exercise(Landroid/content/Context;)Ljava/lang/String;

    move-result-object v3

    invoke-virtual {v1, v2, v3}, Landroid/os/Bundle;->putString(Ljava/lang/String;Ljava/lang/String;)V

    :cond_18
    const-string v2, "gateway"

    invoke-virtual {p0}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->getTargetContext()Landroid/content/Context;

    move-result-object v3

    invoke-static {v3}, Lorg/efootballrevival/runtimeprobe/EmbeddedGateway;->exercise(Landroid/content/Context;)Ljava/lang/String;

    move-result-object v3

    invoke-virtual {v1, v2, v3}, Landroid/os/Bundle;->putString(Ljava/lang/String;Ljava/lang/String;)V

    const-string v2, "PASS"

    invoke-virtual {v1, v0, v2}, Landroid/os/Bundle;->putString(Ljava/lang/String;Ljava/lang/String;)V

    const/4 v2, -0x1

    invoke-virtual {p0, v2, v1}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->finish(ILandroid/os/Bundle;)V
    :try_end_2e
    .catchall {:try_start_7 .. :try_end_2e} :catchall_2f

    goto :goto_42

    :catchall_2f
    move-exception v2

    const-string v3, "FAIL"

    invoke-virtual {v1, v0, v3}, Landroid/os/Bundle;->putString(Ljava/lang/String;Ljava/lang/String;)V

    const-string v0, "error"

    invoke-static {v2}, Landroid/util/Log;->getStackTraceString(Ljava/lang/Throwable;)Ljava/lang/String;

    move-result-object v3

    invoke-virtual {v1, v0, v3}, Landroid/os/Bundle;->putString(Ljava/lang/String;Ljava/lang/String;)V

    const/4 v0, 0x0

    invoke-virtual {p0, v0, v1}, Lorg/efootballrevival/runtimeprobe/EmbeddedGatewayInstrumentation;->finish(ILandroid/os/Bundle;)V

    :goto_42
    return-void
.end method
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService$$ExternalSyntheticLambda0.smali
--- BEGIN SMALI ---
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
--- END SMALI ---

**DEX file:** classes7/org/efootballrevival/runtimeprobe/EmbeddedGatewayService.smali
--- BEGIN SMALI ---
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
--- END SMALI ---

## C. Provider implementation bodies

### org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali
**DEX file:** classes7/org/efootballrevival/runtimeprobe/ResourceDocumentsProvider.smali
--- BEGIN SMALI ---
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
--- END SMALI ---

### org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali
**DEX file:** classes8/org/efootballrevival/bootstrap/EfootxiUpdateProvider.smali
--- BEGIN SMALI ---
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
--- END SMALI ---

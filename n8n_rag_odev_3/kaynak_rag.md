# Odoo ERP RAG Asistanı | Kaynaklar ve RAG Ayarları
**İncelenen ürün/sürüm:** Odoo 19.0 (Purchase / Inventory / Accounting)  

## 1. Kullanılan resmî kaynak bağlantıları
Teklif talebi (RFQ) ve satın alma siparişi (PO) | [Requests for Quotation](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/rfq.html) |

Fatura kontrol politikaları ve üçlü eşleştirme | [Control Policies](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/control_bills.html) |

Tedarikçi faturası işlemleri | [Manage Vendor Bills](https://www.odoo.com/documentation/19.0/applications/inventory_and_mrp/purchase/manage_deals/manage.html) 

## 2. Kullanılan RAG ayarları
| Vector Database | **Supabase PostgreSQL + pgvector** |

| Embedding modeli | **Ollama `bge-m3:latest`** |

|Chat LLM |	qwen3.5:4b |

| Chunk Size | **800** |

| Chunk Overlap | **100** |

| Chunk birimi | **Karakter** (Recursive Character Text Splitter) |

| Retrieval Top-K | **4** |

| Kaynak doküman sayısı | **4** |

| Oluşan chunk sayısı | **20** |



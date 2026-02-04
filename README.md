# Recuperação do Lenovo Iomega ix2-dl / ix2-ng (Unbrick Method)

Este repositório documenta o método definitivo para recuperar um NAS Lenovo Iomega ix2-dl (ou ix2-ng) que não inicia ou que precisa de troca de discos (Bare Metal Restore), focando especificamente na solução do problema de "Link Flapping" que impede o boot via rede em computadores modernos.

## 📄 O Problema
Ao tentar o método tradicional de recuperação via TFTP/Cabo Direto, placas de rede Gigabit modernas demoram para negociar a velocidade, fazendo com que o NAS perca a janela de tempo para receber o IP e o arquivo de boot.

## 🛠️ A Solução (Resumo)
Utilizar um **Mikrotik** (ou switch gerenciável) em modo Bridge para manter o link elétrico ativo e gerenciar o DHCP Server com as opções de boot (Next Server), enquanto o PC atua apenas como servidor de arquivos TFTP.

**[ BAIXE O MANUAL COMPLETO (PDF) AQUI NESTE REPOSITÓRIO ](./Manual_Recuperacao_ix2.pdf)**

---

## ⬇️ Arquivos Necessários (Downloads)

Para realizar este procedimento, você precisará do firmware de recuperação (versão 4.0.2 ou similar). Devido a direitos autorais, recomendamos baixar os arquivos diretamente das fontes da comunidade onde eles são preservados:

* **Pacote de Recuperação (ix2-ng-4.0.2.9960-recovery.zip):**
    * Fonte Principal (Fórum 4PDA): [Tópico de Recuperação Lenovo Iomega IX-2-ng](https://4pda.to/forum/index.php?showtopic=1079501)
    * *Nota: É necessário registro no fórum para baixar.*

* **Ferramentas:**
    * [Tftpd64 Portable](https://pjo2.github.io/tftpd64/) (Servidor TFTP/DHCP para Windows)
    * [WinBox](https://mikrotik.com/download) (Para gerenciar o Mikrotik)

---

## 🏆 Créditos e Referências

Esta solução foi consolidada com base em documentação técnica e discussões de grandes comunidades de hardware e infraestrutura. Agradecimentos especiais aos pioneiros que desvendaram o hardware deste equipamento:

1.  **Fórum 4PDA (Rússia):** Pela preservação dos arquivos de firmware e métodos de particionamento manual.
    * [Link do Tópico Oficial](https://4pda.to/forum/index.php?showtopic=1079501)
2.  **Doozan Forums:** Pela extensa documentação sobre o U-Boot e o kernel Linux para dispositivos Kirkwood (Marvell).
    * [Link do Fórum Doozan](https://forum.doozan.com/read.php?2,16328)
3.  **NAS-Central (Arquivo):** Pela base de conhecimento histórica sobre dispositivos Iomega.

---

**Autor da Solução de Infraestrutura:** Vanderlei
*Especialista em Infraestrutura de Redes*

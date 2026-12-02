# Script-force-update
Esse script foi criado para rodar em massa para usuários da empresa que não mantém o Windows Update em dia, sejam "forçados" a atualizar e reiniciar a maquina. 

Consiste em verificar se existe atualizações importantes no windows "Prévias não são obrigatórias" e assim seguindo forçando o update que na maioria das vezes seja recomendado pelo próprio Windows o reboot da maquina. Ele avisará o usuario que tem atualizações pendentes e que a maquina será atualizada em 30 minutos "tempo pode ser ajustado".


# ==========================================
# Windows Update + Reinicialização
# Versão para Acronis Cyber Protect
# ==========================================
$LogFile = "C:\Windows\Temp\WindowsUpdate-Acronis.log"
try {
    $Data = Get-Date -Format "yyyy-MM-dd HH:mm:ss"
    "[$Data] Iniciando script" | Out-File $LogFile -Append -Force
    # Inicia procura por atualizações
    Start-Process usoclient.exe -ArgumentList "StartScan" -WindowStyle Hidden
    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] StartScan executado" | Out-File $LogFile -Append
    # Inicia download
    Start-Process usoclient.exe -ArgumentList "StartDownload" -WindowStyle Hidden
    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] StartDownload executado" | Out-File $LogFile -Append
    # Inicia instalação
    Start-Process usoclient.exe -ArgumentList "StartInstall" -WindowStyle Hidden
    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] StartInstall executado" | Out-File $LogFile -Append
    # Verifica reinício pendente
    $RebootRequired =
        (Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\WindowsUpdate\Auto Update\RebootRequired") -or
        (Test-Path "HKLM:\SOFTWARE\Microsoft\Windows\CurrentVersion\Component Based Servicing\RebootPending")
    if ($RebootRequired) {
        "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Reboot pendente detectado" | Out-File $LogFile -Append
        Start-Process shutdown.exe -ArgumentList "/r /f /t 1800 /c `"Atualizações do Windows concluídas. Reinicialização em 30 minutos.`""
        "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Reinicialização agendada" | Out-File $LogFile -Append
    } else {
        "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Nenhum reboot pendente" | Out-File $LogFile -Append
    }
    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] Script finalizado com sucesso" | Out-File $LogFile -Append
    exit 0
}
catch {
    "[$(Get-Date -Format 'yyyy-MM-dd HH:mm:ss')] ERRO: $($_.Exception.Message)" | Out-File $LogFile -Append
    exit 1
}

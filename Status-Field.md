**Overview**

This documentation outlines the Status Field employed in the project like In Progress, Progress, Device connected, No device is connected and No device is connected

**Signals**

void transferStarted();  
void transferCompleted();  

**Signal usage**

if (m_overallProgress >= 1.0) {
        m_progress = 0;
        m_overallProgress = 0;
        emit progressChanged(m_progress);
        emit overallProgressChanged(m_overallProgress);
    }
    m_running = true;
    m_timer->start(100);
    emit transferStarted();
}## ## 